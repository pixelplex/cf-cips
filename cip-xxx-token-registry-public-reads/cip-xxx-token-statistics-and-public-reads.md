<pre>
  CIP: TBD
  Layer: Applications
  Title: Token Statistics and Public Reads
  Author: PixelPlex Inc. (Uladzislaŭ Dzemidovich, Eugene Birski)
  Discussions-To: https://lists.sync.global/g/cip-discuss/topic/cip_proposal_token_registry/122772779
  Status: Draft
  Type: Standards Track
  Created: 2026-11-23
  License: CC0-1.0
  Requires: 0056, 0112
</pre>

## Abstract

This CIP lets the registry of a CIP-0056 instrument, including one on Token Standard V2 (CIP-0112), publish data about it without authentication, in one format for every registry. The statistics API serves fixed periodic reports of eight statistics, such as supply, holders, and transfers, and withholds values below disclosure thresholds. The public reads API serves the position, balance changes, and transfers of a party that the caller names, and, if the issuer chooses, the list of holders and every transfer of the instrument. The instrument admin turns on each statistic and each read separately through the `supportedApis` map of CIP-0056; with none turned on, nothing is published. Statistics derived from holdings work on CIP-0056 alone; issuance, transfers, active accounts, and the events and activity reads need the CIP-0112 event log. An issuer can keep an instrument private, publish chosen aggregates, or make it fully public.

## Motivation

Under the Canton token standard, CIP-0056 and its second version CIP-0112, a holding is visible only to its stakeholders, and the CIP-0112 event log only to the instrument admin and the parties to a transfer. Apart from the total supply that the token metadata API can serve, there is no standard way to see how an instrument is held and used. Explorers and data providers build this per registry, or go without.

Issuers want different amounts of openness. Stablecoins, tokenised funds, and bank assets are on Canton for its privacy, yet many of their issuers want to show adoption. Utility tokens, like Canton Coin, can be fully public, as on Ethereum and other public chains. So we propose that an issuer chooses one of three options when it issues a token, or later:

1. Publish nothing. This is the default, and the token stays as private as it is today.
2. Publish only aggregate statistics, each of which the issuer turns on separately. Values that would single out a holder are withheld.
3. Make the token fully public. Anyone can read the balances and transfer history of a party they name, and the statistics are published exactly. The issuer can also publish the list of holders and every transfer of the token, as explorers of public chains show them.

The Canton Development Fund roadmap asks for standardised tooling for issuers to publish public aggregates under [RFP-11 Public verifiability](https://github.com/canton-foundation/canton-dev-fund/blob/main/2026-2028-strategic-roadmap.md). This CIP standardises what a registry computes. Verification can build on it, for example through the Canton Asset Data Feed.

For each statistic, the table gives its readers, the issuer's reason to publish it, and its closest analogue. The last two columns apply two privacy tests: whether a retail holder would object, and whether the statistic can move markets or reveal an institution's position.

| Statistic | Readers | Why publish | Analogue | Retail holder objects | Moves markets or reveals positions |
| --- | --- | --- | --- | --- | --- |
| Supply | Data providers, lenders, indexes | Backing matches supply | Etherscan; GENIUS Act monthly reports of outstanding issuance | No | Thin funds: one subscription |
| Circulating supply | Listing sites, indexes | Free float | CoinGecko; free float of shares | No, unless two holders dominate | The issuer's treasury size; one dominant holder |
| Locked supply | Lenders, risk teams, DeFi analytics | Use as collateral | Total value locked | No, unless two holders dominate | One large pledge |
| Issuance | Data providers | Demand and redemptions | Circle's mint and burn figures | No | Thin funds: one subscription |
| Holders | Exchanges, risk teams | Adoption; a MiCA significance criterion | Etherscan, rwa.xyz | No | Thin funds: a narrow investor base |
| Balance distribution | Listing and risk teams | Breadth without names | Coin Metrics balance buckets | No | Sparse top ranges |
| Transfers | Data providers, indexes | Use; a MiCA significance criterion | Token Terminal; FINRA TRACE aggregates for thin bonds | No, unless two parties dominate | One large trade |
| Active accounts | Adoption analytics | Engagement | rwa.xyz active addresses | No | Thin funds: one institution's onboarding |

The statistics measure the ledger. The issuer's regulatory figures can use other cut-off times and definitions and need not match them.

## Copyright

This CIP is licensed under CC0-1.0: [Creative Commons CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/)

## Specification

This CIP uses instrument, registry URL, and `supportedApis` as CIP-0056 defines them, and account and event log as CIP-0112 defines them.

The OpenAPI definitions [`statistics-v1.yaml`](open-api/statistics-v1.yaml) and [`public-reads-v1.yaml`](open-api/public-reads-v1.yaml) are normative for paths, parameters, field types, and status codes. This text is normative for everything else and wins in a conflict.

### Terminology

- The instrument admin is `InstrumentId.admin`, which equals `adminId` in the registry info.
- A server is one deployment at one registry URL. A decentralised instrument admin has one per node.
- A holding is an active contract that implements `HoldingV1`, `HoldingV2`, or both, whose view has `instrumentId` equal to `{admin: <instrument admin>, id: <instrumentId of the path>}`, and whose signatories, as its create event reports them, include the instrument admin. Its view is its `HoldingV2` view, or its `HoldingV1` view if it implements only `HoldingV1`.
- The owner of an account is its `owner` party. The owners of a set of accounts are the distinct owner parties among them, so one party with several accounts is one owner, and each party of an institution is an owner of its own.
- A counted account is a regular account whose owner is neither the instrument admin nor one of the `excludedOwners`, the parties that act for the admin, such as treasury, operations, or bridge escrow parties. An account is not a beneficial owner, and an omnibus account counts once.
- A counted leg is a leg side of the instrument with `side` `SenderSide` whose `account`, the sender, and `otherside`, the receiver, are counted accounts of different owners.

The examples in this section follow one registry. It serves `PRIVUSD`, a stablecoin that publishes statistics only, and `EXUSD`, which also lists the three reads.

### Listing

Each statistic and each read has its own key in the `supportedApis` map of `GET {registryUrl}/registry/metadata/v1/instruments/{instrumentId}`. These keys name off-ledger HTTP APIs that have no Daml package. Listing a key publishes that read, or that statistic from the first whole period it is listed for, and removing it stops further publication. Its value is the minor version of its API, `0` here, and `v1` is the major version. All statistics keys of an instrument carry the same value, the minor version of the statistics API that the server implements, and likewise all read keys for the public reads API. `XXXX` stands for the number of this CIP.

| Key | Publishes | Token standards |
| --- | --- | --- |
| `cip-XXXX-statistics-supply-v1` | [Supply](#supply) | CIP-0056, CIP-0112 |
| `cip-XXXX-statistics-circulating-supply-v1` | [Circulating supply](#circulating-supply) | CIP-0056, CIP-0112 |
| `cip-XXXX-statistics-locked-supply-v1` | [Locked supply](#locked-supply) | CIP-0056, CIP-0112 |
| `cip-XXXX-statistics-issuance-v1` | [Issuance](#issuance) | CIP-0112 |
| `cip-XXXX-statistics-holders-v1` | [Holders](#holders) | CIP-0056, CIP-0112 |
| `cip-XXXX-statistics-balance-distribution-v1` | [Balance distribution](#balance-distribution) | CIP-0056, CIP-0112 |
| `cip-XXXX-statistics-transfers-v1` | [Transfers](#transfers) | CIP-0112 |
| `cip-XXXX-statistics-active-accounts-v1` | [Active accounts](#active-accounts) | CIP-0112 |
| `cip-XXXX-public-reads-positions-v1` | [Holder position](#holder-position) | CIP-0056, CIP-0112 |
| `cip-XXXX-public-reads-balance-changes-v1` | [Balance changes](#balance-changes) | CIP-0056, CIP-0112 |
| `cip-XXXX-public-reads-events-v1` | [Events](#events) | CIP-0112 |
| `cip-XXXX-public-reads-holders-v1` | [Holder list](#holder-list) | CIP-0056, CIP-0112 |
| `cip-XXXX-public-reads-activity-v1` | [Activity](#activity) | CIP-0112 |

1. A registry MUST list a key for each instrument for which it serves that statistic or read, and only for those.
2. A registry MUST NOT list a key for an instrument whose holdings are not all signed by the instrument admin.
3. A registry MUST NOT list the issuance, transfers, active-accounts, events, or activity key for an instrument unless its event log meets CIP-0112.
4. A registry MUST NOT list the balance-changes, events, or holders key without the positions key, or the activity key without the events key.
5. A registry SHOULD NOT list a statistics key for an instrument whose holdings can be assigned to a synchronizer other than the Global Synchronizer.
6. A registry MUST NOT list a statistics key for an instrument whose admin is decentralised, served by more than one server.
7. A registry MUST NOT list a read key earlier than 30 days after the instrument admin made the listing public in a document of the instrument.

A registry that serves only some of the statistics or reads conforms to this CIP.

The keys combine into three typical profiles. They are informative, and an issuer can list any combination that the rules above allow.

| Profile | Keys listed |
| --- | --- |
| Private | None |
| Aggregates | Any subset of the statistics keys |
| Public | The positions, balance-changes, and events keys, optionally the holders and activity keys, and optionally statistics keys, which are then exact |

A server keeps records of the listings:

- It reads `supportedApis` at least hourly and before it computes a report.
- It records a listing at the later of its ingested record time and the current time, and a removal at its last reading that still showed the key.
- It keeps the records while it serves data. Without them it treats every key as first listed when it first reads it, but the period length stays and no second backfill is allowed.

A key counts for a period when, by these records, it was listed for the whole period.

For example, the registry lists every statistics key of `PRIVUSD` except circulating supply at 14:00 UTC on Tuesday 1 December 2026, with the period `day`. That day is not a whole listed period, so the first report covers 2 December and, with the default `lag`, appears just after 00:00 on 3 December. The issuer of `EXUSD` announces the read keys in the instrument's documentation on 1 December 2025, so the registry can list them from 31 December 2025.

Statistics for a decentralised instrument admin are out of scope of this version. Its servers would answer from different participants, and a value that one server suppresses and another publishes would leak. A decentralised admin can list the read keys, and all its servers MUST then serve the same keys.

A client finds the registries of an instrument admin through the registry URLs in the admin's CNS entry, as CIP-0056 describes, lists their instruments with `GET {registryUrl}/registry/metadata/v1/instruments`, and reads which statistics and reads each one publishes from its `supportedApis`.

### Common rules

- Servers MUST serve both APIs without authentication, and SHOULD allow cross-origin requests from any origin.
- Values are encoded as the JSON Ledger API encodes them, and holding views are forwarded as it encodes them. Times are RFC 3339 in UTC with up to microsecond precision, which clients keep. Servers and clients compare times as instants, never as strings. Amounts that a server computes are `Decimal` strings without an exponent, with one or more digits after the point and no trailing zeros beyond the first. Servers sum them as `Decimal` values, and clients compare them as numbers.
- Lists are paged as in the CIP-0056 metadata API, and servers SHOULD cap `pageSize`. Strings are ordered by Unicode code point.
- Servers ignore unknown parameters, and clients unknown fields. A client sends a parameter of minor version n only if the key's value is at least n.

Errors use the CIP-0056 error body, a JSON object with a string field `error`:

| Status | `error` | When |
| --- | --- | --- |
| 400 | `bad-request` | A parameter is missing or invalid, or two parameters exclude each other. |
| 400 | `invalid-page-token` | The server does not accept the `pageToken`. The client restarts without it. |
| 404 | `unknown-instrument` | The registry does not serve the instrument. |
| 404 | `not-enabled` | The key of the read is not listed, or the instrument never listed a statistics key. |
| 429 | `rate-limited` | The server limits the call rate. |
| 500 | `view-failed` | A view that holder position or balance changes depends on failed. |
| 500 | any other text | The server failed to answer. |
| 503 | any text | The server has not finished its initial ingestion. |

Servers SHOULD send `Retry-After` with 429 and 503. Clients retry 429, 503, and 500 other than `view-failed`.

### Ledger data

A server MUST derive every answer only from what its own participant serves to the instrument admin party: the updates in the `TRANSACTION_SHAPE_LEDGER_EFFECTS` shape and the active contracts, with their `HoldingV1` and `HoldingV2` interface views. The server subscribes for that party with cumulative filters that combine a wildcard filter with interface filters for `HoldingV1` and `HoldingV2`, with `includeInterfaceView` set. A wildcard filter alone returns no interface views. The server requests reassignments with the same filters.

Every value covers only contracts assigned to the Global Synchronizer, identified by its logical synchronizer id, and updates on it. Holdings elsewhere or in an incomplete reassignment are part of no statistic or read. A server that moves to a new participant, for example after a synchronizer migration, keeps its stored history, reports, and listing records, and can reject earlier page tokens of the reads.

A server keeps for each holding, while it is active, the view that it ingested with its create or assign event or initial active contract set. A view whose `viewStatus` is not OK, or whose `amount` is negative, is a failed view.

The account of a holding that implements `HoldingV2` is `account` in its view. For a holding that implements only `HoldingV1`, it is the account that the standard upcast of `splice-token-standard-utils` derives:

- `owner` is the view `owner`, or none when that is the stub party `specialAccountOwnerStubV1`, `cip-112_no-owner::1220000000000000000000000000000000000000000000000000000000000000abcd`;
- `provider` is the value of the metadata key `cip-112/account.provider` parsed as a party id, or none if the key is absent or not a party id;
- `id` is the value of the metadata key `cip-112/account.id`, or `""`.

An account without an owner is a special account. The special account `cip-112/mint` is the account with no owner and `id` `cip-112/mint`, whatever its provider, and likewise for `cip-112/burn`. Other accounts are regular, and only their holdings count. Two accounts are equal when their `owner`, `provider`, and `id` are equal, where an absent field equals `null`. The balance of an account is the sum of the view `amount` of its holdings, locked or not. Value kept in contracts that do not implement `HoldingV1` or `HoldingV2`, for example in some pending allocations, is part of no balance or statistic. The state at a time t is the state after every update whose record time is before t.

In each update, the server selects the exercises of `EventLog_HoldingsChange` of the interface `#splice-api-token-transfer-events-v2:Splice.Api.Token.TransferEventsV2:EventLog` whose argument `admin` is the instrument admin and that are not nested under another such exercise. It recognises the choice by `choice` and by the package name, module, and entity of `interfaceId`, whatever the package version. An exercise E is nested under F when `F.nodeId < E.nodeId ≤ F.lastDescendantNodeId`. `logIndex` is the 0-based position of an exercise among the selected exercises of its update, ordered by `nodeId`. Node ids can differ between participants, so only their order is used.

Each entry of the `transferLegSides` of a selected exercise whose `instrumentId` equals the instrument is a leg side of the instrument, reported on the `account` of the exercise. Leg sides with an `amount` of zero or below are ignored.

The server cannot prove that the event log is complete, but it checks it against the holdings. A transaction fails the check when it changes the balance of the instrument in a regular account that the instrument admin does not own and has no selected exercise reported on that account. Reassignments carry no exercises and are not checked. Fees reported only in metadata pass, since the exercise exists. The check detects omitted reports, not wrong amounts. A transaction that fails the check makes the issuance, transfers, and active accounts entries of its period `unavailable`, and the server SHOULD alert its operator. For each party whose account it changed, the server SHOULD also move the `historyStart` of the events read past it.

### Statistics

#### Reports

`GET {registryUrl}/registry/statistics/v1/instruments/{instrumentId}/reports`

A report holds the statistics of one instrument for one period. The period length, `day`, `week`, or `month`, is set at the first listing of a statistics key. Periods start at 00:00 UTC, weeks on Monday and months on the first day. The registry MAY change the period length from a time that starts a period of both the old and the new length, such as a Monday for `day` and `week` or the first day of a month for `day` and `month`. Between `week` and `month` that is a Monday that is also the first of a month, which is rare. Periods never overlap, and each report shows its length in `parameters`. A period contains the updates whose record time is at or after `periodStart` and before `periodEnd`.

Supply, circulating supply, locked supply, holders, and balance distribution are state statistics of the state at `periodEnd`. Issuance, transfers, and active accounts are flows over the updates of the period.

A report exists for a period only when at least one statistics key counts for it, and it has an entry for each statistic whose key counts and is still listed at publication (rule 2). A report left without entries is not published. The entries are named `supply`, `circulatingSupply`, `lockedSupply`, `issuance`, `holders`, `balanceDistribution`, `transfers`, and `activeAccounts`.

1. A server MUST NOT publish statistics for other intervals than these periods, and MUST NOT publish the values of a `suppressed` entry in any way, not even as part of a longer interval.
2. A server MUST NOT compute a report before it has ingested an offset checkpoint whose record time for the Global Synchronizer is at or after `periodEnd`, and MUST NOT publish it before `periodEnd` plus `lag`. It publishes reports in order of `periodEnd`, except for configured backfill. It publishes an entry only if the key of its statistic is listed at its last reading of `supportedApis` before publication; otherwise the entry is absent.
3. A server MUST NOT change a published value. A registry MAY replace a published entry by a `withdrawn` entry, for example when the value was wrong or a regulator asks for it, and MUST NOT publish values for that period again.
4. A change of `lag` applies to every report not yet published. A change of `minHolders`, of the excluded owners, or of the period length applies from a `periodStart` after the change that the registry configures with it, so that every server applies it to the same periods.
5. The status of an entry changes only from `published` to `withdrawn`.

A report carries `periodStart`, `periodEnd`, `updatedAt`, `parameters`, and `statistics`, the map of entries. `updatedAt` is when the server last published or changed one of the report's entries. Only entries with `status` `published` carry values. The other values of `status` are:

- `suppressed`: a disclosure rule withheld the values;
- `unavailable`: the server lacks the data. Either, for a flow, it has not ingested every update of the period, the event log did not meet CIP-0112 for the whole period, or a transaction of the period failed the event log check; or the view failed for a contract that is active at `periodEnd`, implements `HoldingV1` or `HoldingV2`, and is signed by the instrument admin. Such a failed view makes every entry other than issuance `unavailable`, since disclosure rule 1 cannot be evaluated. A failed view carries no instrument id, so this holds for every instrument of that admin, and a server SHOULD alert its operator;
- `withdrawn`: the registry withdrew the values after publishing them.

With the first listing, the instrument admin MAY configure the server to report earlier periods, back to the record time from which it has ingested every update of the instrument, and for flows from which the event log meets CIP-0112. These reports use the parameters of the first listing, with its statistics keys counted as listed and the read keys as not listed. Removing a key stops new entries. Published reports stay readable, even after the last statistics key is removed.

The response carries `instrumentId`, the `InstrumentId` of CIP-0056 with `admin` and `id`, so that a report stays attributable when it is stored or passed on; `asOf`, the record time up to which the server has ingested; the instrument's `period`; `lastUpdatedAt`, the latest `updatedAt` of any report of the instrument, or null if there is none; `syncEpoch`; and the reports by `periodEnd` descending. `period` is the current period length. The `pageToken` is a time, the `periodEnd` of the last report of the previous page, and the server returns earlier reports. A client can set any time at any server.

With the optional parameter `updatedAfter`, a time, the server returns only the reports whose `updatedAt` is later, in the same order and paging, while `lastUpdatedAt` still covers all reports. A server MUST give each publication, withdrawal, or backfill an `updatedAt` later than any it has served for the instrument and make the change readable in the same atomic step. The reports of a response and its `lastUpdatedAt` come from one state of the server.

A client that keeps reports reads every page of a sync and passes the smallest `lastUpdatedAt` of those pages as `updatedAfter` in the next one. This stays correct with cached pages, at the cost of reading some reports twice. After an unfinished sync the client keeps its previous value. A server MUST change `syncEpoch` whenever it cannot guarantee these rules against its earlier responses, for example after a restore from backup or a move to another deployment behind the same URL. A client whose stored `syncEpoch` differs, or that changes server, syncs again without `updatedAfter`.

Servers SHOULD let shared caches keep the first page, and any page requested with `updatedAfter`, no longer than an hour or until the next possible publication, whichever is earlier, and other pages no longer than a day.

#### Definitions

##### Supply

`totalSupply` is the sum of the balances of all regular accounts at `periodEnd`, including those of the instrument admin and of `excludedOwners`. The token metadata API can serve a total supply of its own definition. A registry hiding single issuances SHOULD update the `totalSupply` of its token metadata no more often and no earlier than it publishes the supply entry.

##### Circulating supply

`circulatingSupply` is the sum of the balances of counted accounts at `periodEnd`.

##### Locked supply

`lockedSupply` is the sum of the view `amount` of the holdings of counted accounts at `periodEnd` whose view carries a `lock`, expired or not, as in the holder position. It shows how much of the free float is pledged, for example as collateral or for pending settlement.

##### Issuance

`minted` is the sum of `amount` over the leg sides of the instrument in the period with `side` `ReceiverSide` and `otherside` the special account `cip-112/mint`, and `burned` the same sum for `SenderSide` and `cip-112/burn`. CIP-0112 recommends this form for mints and burns that users request through allocations, and Canton Coin and the `logMint` and `logBurn` helpers of `splice-token-standard-utils` use it. Other mints and burns, and fees outside the legs, can make `minted` minus `burned` differ from the change of `totalSupply`. On CIP-0056 alone there is no issuance entry, and the change of `totalSupply` between two reports is the net issuance.

##### Holders

`count` is the number of counted accounts with a positive balance at `periodEnd`.

##### Balance distribution

`buckets` counts the counted accounts with a positive balance at `periodEnd` by balance range. The boundaries are the powers of ten from 10<sup>s</sup> to 10<sup>s+9</sup> in units of the instrument, where s is the parameter `bucketShift`. The eleven buckets are below 10<sup>s</sup>, from 10<sup>e</sup> up to 10<sup>e+1</sup>, and 10<sup>s+9</sup> and above. Each bucket carries `lower`, inclusive, `"0.0"` for the first, `upper`, exclusive, `null` for the last, and `count`. Bucket counts are rounded separately, so their sum can differ from the holders count.

##### Transfers

`count` is the number of counted legs in the period, and `volume` the sum of their `amount`. Transfers from or to the accounts of the instrument admin and of `excludedOwners`, such as treasury distributions, are not counted, so explorers should label `volume` as volume between holders.

##### Active accounts

`count` is the number of distinct counted accounts that sent or received at least one counted leg in the period.

#### Disclosure control

Besides the period length, the registry chooses four parameters per instrument:

| Parameter | Meaning | Default |
| --- | --- | --- |
| `lag` | Time after `periodEnd` before publication, an ISO 8601 duration in days, hours, minutes, and seconds only, such as `P7D` | `PT0S` |
| `minHolders` | Minimum number of owners of counted accounts with a positive balance, at least 10 | 10 |
| `excludedOwners` | Parties whose accounts are not counted, configured privately; reports carry only `excludedOwnerCount` | Empty |
| `bucketShift` | The exponent s of the lowest bucket boundary 10<sup>s</sup>, from -9 to 9, set at the first listing of the balance distribution key and never changed; for example -3 for a token with balances mostly below 1 | 0 |

The thresholds count owners, while the published counts count accounts. A server MUST apply these rules to the exact values before rounding:

1. When the counted accounts with a positive balance at `periodEnd` have fewer than `minHolders` owners, every entry other than supply and issuance is `suppressed`.
2. An active accounts entry is `suppressed` when the active accounts have fewer than 5 owners.
3. A transfers entry is `suppressed` unless `count`, the number of sender owners, and the number of receiver owners are each at least 5, and the two largest sender owners together sent, and the two largest receiver owners together received, at most 75% of `volume`.
4. In the balance distribution, the server merges the last bucket into the one below while its accounts have fewer than 5 owners. Then, going upwards from the first bucket, it merges each bucket whose accounts have fewer than 5 owners with the bucket above and checks the result again. A merged bucket spans the ranges of its parts. An owner whose accounts fall into several buckets counts in each of them.
5. A circulating supply entry is `suppressed` unless the two largest owners of counted accounts together hold at most 75% of `circulatingSupply`.
6. A locked supply entry is `suppressed` unless the counted accounts with locked holdings of positive amount have at least 5 owners and the two largest of these owners together hold at most 75% of `lockedSupply`.

Counts are rounded down to a multiple of 5, and `volume` and `lockedSupply` to 2 significant digits, with ties away from zero. Supply, circulating supply, and issuance are not rounded.

When the holders or the events key counts for the period, the statistics of state, namely supply, circulating supply, locked supply, holders, and balance distribution, are exact. When the events key counts, the flow statistics, issuance, transfers, and active accounts, are exact too. The rules and rounding do not apply to exact statistics, and an exact balance distribution lists all eleven buckets, including empty ones. The rules apply to every other statistic, also when the positions key alone counts. The parameters `exactState` and `exactFlows` say which applied.

For example, on 6 December one owner sent 80% of the `PRIVUSD` volume between holders, so its transfers entry for that day is `suppressed`. On 7 December fewer than 5 owners hold 10<sup>6</sup> or more, so the buckets from 10<sup>6</sup> up merge into the bucket from 10<sup>5</sup>, which then has `upper` null. The same report rounds 1437 holder accounts to 1435, a volume of 27384112.5 to "27000000.0", and a locked supply of 6271450.0 to "6300000.0". `EXUSD` lists the positions and events keys, so its report is exact and publishes its seven holders, which `minHolders` would otherwise suppress. The examples in `statistics-v1.yaml` show both reports in full.

### Public reads

Each response of a read carries `asOf`, a record time up to which it reflects every update. Servers SHOULD advance it with the offset checkpoints of the Ledger API and SHOULD NOT let it decrease between responses of one registry URL, and clients treat an older `asOf` as stale. A well-formed party id with no data gets 200 with zero sums and empty lists. A `party` equal to the instrument admin is a `bad-request` in every read by party, and the holder list and activity leave out the admin's accounts, so that listing a read key does not publish the balance of the issuer's treasury.

In the examples below, the registry mints 19 `EXUSD` to Alice. She locks 4, which splits her holding into 15 and 4, and then sends 5 to Bob in one update that archives her 15.0 and creates 10.0 for her and 5.0 for Bob.

#### Account selection

A party's accounts are the regular accounts it owns. The reads by party take the same optional parameters to select among them, and the holder list and activity take none. Omitting both `provider` and `noProvider` selects accounts with any provider, and omitting both `accountId` and `defaultAccount` selects accounts with any id.

- `provider=<party>` selects accounts with that provider, and `noProvider=true` those without one.
- `accountId=<text>` selects accounts with that non-empty id, and `defaultAccount=true` those with the id `""`.

`provider` with `noProvider=true`, `accountId` with `defaultAccount=true`, and an empty `accountId` are each a `bad-request`.

#### Holder position

`GET {registryUrl}/registry/public-reads/v1/instruments/{instrumentId}/holder?party={partyId}`

The response gives the position of one party in one instrument:

- `total`, `unlocked`, and `locked`: sums of the view `amount` over the holdings in the selected accounts, only on the first page, which is requested without `pageToken`. A holding counts as locked while its view carries a `lock`, expired or not. `total` equals `unlocked` plus `locked`.
- `holdings`: one entry per holding, with its contract id, the interface id of the view in package-name form, `createdAt`, and the view. The server MUST NOT drop or add view fields. Entries are ordered by contract id ascending.
- `changedAt`: the record time of the latest update at or before `asOf` that created, archived, assigned, or unassigned a holding in the selected accounts. If the server cannot know it, for example after pruning, it is the later of the latest such update it knows and its ingestion start, and null only when the accounts hold nothing and no such update is known.

Alice's position then has `total` "14.0", `unlocked` "10.0", and `locked` "4.0".

The optional parameter `lock`, `all` (default), `unlocked`, or `locked`, filters only `holdings`.

`createdAt` is the ledger effective time of the creating transaction, to which a lock's `expiresAfter` is relative, and is not ordered against the record times `changedAt` and `asOf`.

The read MUST fail with 500 and `view-failed` if the view failed for a contract that is active, implements `HoldingV1` or `HoldingV2`, is signed by the instrument admin, and has the queried party as a stakeholder. A failed view carries no instrument id, so such a contract fails the party's position in every instrument of that admin.

The `pageToken` is the contract id of the last holding of the previous page, valid at every server, and the server returns greater contract ids. A client that needs a consistent snapshot checks that `changedAt` is equal across pages.

#### Balance changes

`GET {registryUrl}/registry/public-reads/v1/instruments/{instrumentId}/balance-changes?party={partyId}`

The response lists the net change of the balance of each selected account of the party in each update. It needs no event log.

For one update and one account, `delta` is the sum of the view `amount` of the holdings in that account that the update created or assigned to the Global Synchronizer, minus the sum for those that it archived or unassigned. A holding that the update both created and archived adds nothing. Each pair of an update and a selected account with a non-zero `delta` is one balance change:

- `updateId` and `recordTime`: of the transaction or reassignment;
- `account`: the account, with `owner` the queried party and `provider` always present, `null` when none;
- `delta`: the net change, negative when the balance went down.

`updateId` and `account` identify a balance change, and `delta` includes fees paid by archiving holdings. The balance changes of an account between `historyStart` and `asOf` add up to the change of its `total`. Several transfers in one update give one balance change per account, with no reason or counterparty. Alice's balance changes are "-5.0" and "19.0", since her lock moved nothing, and Bob's "5.0" has the same `updateId` as her "-5.0".

The read fails with 500 and `view-failed` when an update between `historyStart` and `asOf` touched a contract whose failed view would fail the party's position, and the server SHOULD move `historyStart` past it for that party.

Balance changes are ordered by `recordTime` descending, then by `updateId` and by the `provider` and `id` of `account` ascending, with `null` first.

#### Events

`GET {registryUrl}/registry/public-reads/v1/instruments/{instrumentId}/events?party={partyId}`

Each leg side of the instrument reported on a selected account of the party, with `otherside` different from that account, is one event of kind `transfer`:

- `kind`: `transfer`. Later minor versions MAY add kinds, each with its own fields and identity. Clients skip kinds they do not know.
- `updateId`, `recordTime`: of the update.
- `logIndex` of the exercise, and `sideIndex`, the 0-based position of the entry in `transferLegSides`.
- `legId`: the reported `transferLegId`, opaque to clients.
- `direction`: `sent` for `SenderSide`, `received` for `ReceiverSide`.
- `counterparty`: `otherside.owner` when the other side is a regular account. Otherwise the event carries `otherAccountId`, set to `otherside.id`. Exactly one of the two is present.
- `account`: the account, with `owner` the queried party and `provider` always present, `null` when none.
- `amount`.

`updateId`, `logIndex`, and `sideIndex` together identify a `transfer` event. A leg between two accounts of the same owner is an event on each account, with `counterparty` the owner. The sender's and the receiver's events of a leg have the same `updateId` and `legId`, and a client may pair them by these only when the pair is unique in the update, since implementations reuse leg ids like `""`, `leg0`, `mint`, and `burn`.

If the registry reports Alice's account in the first event log exercise of her transfer and Bob's in the second, her event has `logIndex` 0, `direction` `sent`, and `counterparty` Bob, and his has the same `updateId` and `legId`, `logIndex` 1, and `direction` `received`. Her mint is an event with `otherAccountId` `cip-112/mint`.

Events need not add up to the change of the position, since an implementation can report fees only in metadata, as Canton Coin does.

Events are ordered by `recordTime` descending, then by `updateId` ascending, and by `logIndex` and `sideIndex` ascending.

#### Holder list

`GET {registryUrl}/registry/public-reads/v1/instruments/{instrumentId}/holders`

The response lists the regular accounts with a positive balance at `asOf`, other than those of the instrument admin. Each entry has:

- `account`: the account, with `provider` always present, `null` when none;
- `total` and `locked`: as in the holder position, for that account;
- `changedAt`: the record time of the latest update at or before `asOf` that changed the holdings of the account, as in the holder position.

Entries are ordered by the `owner`, `provider`, and `id` of `account` ascending, with `null` first. The `pageToken` is an opaque cursor after the account of the last entry of the previous page, valid only at the server that issued it. Each page reflects its own `asOf`, so an account that holds the instrument throughout the reading appears exactly once, with its balance at the `asOf` of its page. Clients that want the largest holders sort the list themselves.

A failed view carries no account or instrument id. When the view failed for a contract that is active, implements `HoldingV1` or `HoldingV2`, and is signed by the instrument admin, the server answers without that contract and sets `incomplete` to true, since it cannot tell whose holding it is.

In the example, the holder list has Alice with `total` "14.0" and `locked` "4.0", and Bob with "5.0" and "0.0".

#### Activity

`GET {registryUrl}/registry/public-reads/v1/instruments/{instrumentId}/activity`

The response lists the events of every regular account of the instrument other than those of the instrument admin, with the fields, identity, and order of [Events](#events). A leg between two regular accounts is two entries, one per side. In the example, the activity has Alice's mint, her `sent` event, and Bob's `received` event.

#### History

For balance changes, events, and activity, the `pageToken` is an opaque cursor valid only at the server that issued it. The order of entries is the same on every server. A client syncs new entries by reading from the first page until it reaches an entry it has.

Each response carries `historyStart`. Every entry whose `recordTime` is at or after `historyStart` and at or before `asOf` is part of the answer. `historyStart` can move forward, for example after pruning, and MUST NOT be earlier than any of these:

1. the record time from which the server has ingested every create, archive, and reassignment of the instrument's holdings and knows the view of every holding active at that time;
2. for events and activity, the record time from which the event log of the instrument meets CIP-0112;
3. the time at which the server recorded the key of the read as listed. When the key is removed and listed again, the new listing counts. No configuration publishes earlier entries.

### Privacy

A suppressed entry shows that a threshold was not met. Supply and issuance are protected by no threshold, and the issuer chooses them knowing that. Exact issuance can show one subscription, and daily supply can show each day's net flow. A rise in holders or active accounts can show the onboarding of one institution. Changes in the upper buckets can show one large holder moving. The change of locked supply between two reports can show one pledge or release, which the dominance rule bounds only within a report. A thin instrument, such as a tokenised fund, is better served by a weekly or monthly period with a lag. An instrument with fewer than 1000 counted holders SHOULD NOT publish the balance distribution with the period `day`.

An instrument held mostly through omnibus accounts of a few custodians has few owners, so its statistics other than supply and issuance stay suppressed however many clients the custodians have.

The thresholds count parties and assume that they are independent. Anyone who controls several parties that hold the instrument can meet a threshold and subtract their own contributions, which reveals the rest within the rounding. The rules protect against a single curious holder, not against a coalition or sybil parties. Instruments that anyone can hold SHOULD use the period `week` or `month` with a lag, and SHOULD NOT list circulating supply or transfers while a few holders dominate.

`totalSupply` minus `circulatingSupply` is the combined balance of the instrument admin and `excludedOwners`, and its change between two reports is their net flow with the counted accounts. Adding a party to `excludedOwners` lowers `circulatingSupply` by that party's balance and raises `excludedOwnerCount` by one, which reveals that balance. The reads refuse the instrument admin, but they cannot refuse the excluded owners without revealing who they are. So the positions, balance changes, and events of the excluded owners stay readable when the read keys are listed, and their accounts appear in the holder list and activity. The positions read also shows the `createdAt` of holdings created before the listing, and so when they were acquired, split, or merged. With the positions key alone, `circulatingSupply` minus the positions of the holders a caller can name is the combined balance of the others.

The reads hide the balance of the instrument admin, not its flows. The events of a holder show transfers from and to the admin as `counterparty`, and the activity lists them all, so with the activity key every distribution from the treasury and every return to it is public.

By following `counterparty`, a caller can rebuild most of the holder set and the transfer graph from one known party, such as an exchange, and a shared `updateId` or `changedAt` links parties. The holders and activity keys publish both outright. Holding views are published unchanged, and their `meta`, account `provider` and `id`, and lock holders and `context` reveal custody relationships and pending counterparties. An instrument admin that lists a read key SHOULD keep personal data out of `meta` and lock `context`. Party ids appear in positions, events, `counterparty`, the holder list, and the activity, and their hint, the part before `::`, often names a person or company. With the holders key the registry publishes the party id of every holder, where before a caller had to know it, and `changedAt` shows when each account last changed. Personal data law, such as the GDPR, can apply to that list. An instrument admin that lists a read key SHOULD tell its holders so, and holders who mind SHOULD use parties without such hints.

Whether publication needs holders' consent depends on the law and contracts of the instrument. In the document that announces a read key (listing rule 7), the instrument admin SHOULD state when a view `amount` is not the spendable amount, for example because of holding fees. One that lists a statistics key SHOULD make that public there too. Removing a key stops further publication, and data already read stays with the readers.

### Security considerations

A server SHOULD rate-limit both APIs and MUST serve them only over HTTPS. It needs only read rights for the instrument admin party, but its database holds the positions and flows of all holders and needs the protection of the participant. Responses are not signed, and clients rely on the registry for correctness and completeness.

Each server of a decentralised admin answers the reads from its own participant. Servers can differ in `asOf`, `historyStart`, and `changedAt`, and in holding views of different package versions. Servers SHOULD send `Cache-Control`. Clients read the holder list and the activity whole, so a server SHOULD serve their pages from a cache with a `max-age`.

### Non-goals

- Concentration measures.
- Statistics for client-chosen intervals, values in other units such as USD, and random noise.
- Signatures, attestations, proofs, reporting to regulators, and publication to selected readers.
- Instrument-wide lists of balance changes.
- History of locks, merges, splits, and instructions or allocations that moved no amount, and the metadata and reason of transfers.
- Reads in ascending order, from a cursor kept across servers, or by an account provider over its accounts.

### API evolution

- Editorial changes need no new version.
- Backwards-compatible changes, like new optional parameters, response fields, event kinds, or statistics, raise the minor version of their API, with an amendment when they change normative behaviour. A new event kind or statistic always needs one, and a new statistic its own key.
- A new holding interface, `direction`, or `status` value, a change to a statistic's definition or to the disclosure rules, and any change that alters or removes behaviour need a new major version with new keys and paths, such as `cip-XXXX-statistics-holders-v2`.

## Rationale

The registry serves the data because its participant hosts the instrument admin, which signs the holdings of every instrument that lists a key and sees its event log. CIP-0056 uses the registry info only for registry-wide APIs, so the keys go into the instrument's `supportedApis`. The token metadata API then says what an instrument publishes without a schema change. One key per statistic lets the registry pick exactly which aggregates it publishes, and separate read keys let it publish balances without their history or the transfer graph. The holder list and activity have keys of their own, so an issuer can answer for named parties without publishing who all of them are. The first draft served named parties only. An issuer that lists the holder list and activity accepts that its holders and their transfers are public, as on public chains.

We publish only fixed, non-overlapping periods with unchanging values, because answers for any interval would let a caller subtract two of them and isolate a transfer. Keys count only for whole periods, so a change of listing cannot make part of a period public. A suppressed period is not carried into a longer interval either, since a caller could isolate it by subtracting a later exact report or transfers it made itself. Flow time series therefore have gaps, which a longer period or a lag avoids.

The rules follow the disclosure control of statistical agencies, which require 3 to 5 contributors per published cell ([FCSM Working Paper 22](https://www.hhs.gov/sites/default/files/spwp22.pdf)). The rule for `volume` follows the (2, 75) dominance rule of the [Australian Bureau of Statistics](https://www.abs.gov.au/about/data-services/data-confidentiality-guide/treating-aggregate-data). It protects the largest contributor against the second largest, who knows its own amount. All thresholds count owners rather than accounts, so that one client with several accounts cannot meet a minimum alone, while the published counts stay counts of accounts, which explorers can compare across registries. No standard exists for token registries, so these values are engineering choices. They are fixed so that a statistic means the same at every registry. Reports give excluded owners only as a count because their party ids would map the issuer's structure.

We add no random noise. On a few dozen accounts, noise that protects them hides the signal, and the privacy loss adds up over daily releases ([NIST SP 800-226](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-226.pdf)). Deterministic values also let an auditor with read access to the admin's data recompute and check them. Statistics of state are exact only when the holder list or the events are public, and flow statistics only with the events. With positions alone, which return only parties the caller names, exact counts would reveal how many holders no caller can name and their balance ranges. The holder list publishes every balance, so exact statistics of state add nothing to it, while it shows no transfers, so flows keep the rules. With events a caller can follow the transfer graph, and exact statistics add only the holders that received nothing but mints or have been inactive since `historyStart`. Concentration is left out because with an exact supply the share of the largest holder is its balance.

CIP-0056 defines no way to derive transfers, which is why the flow statistics and events need the CIP-0112 event log.

The [Canton Asset Data Feed proposal](https://github.com/canton-foundation/canton-dev-fund/blob/main/rfps/financial-markets-standards-verification/2026-10-Fairmint-canton-asset-data-feed.md) of Fairmint and Blockworks syndicates, signs, and anchors asset metrics. This CIP defines what a registry computes and where it serves it. The feed's public aggregate profile requires a suppression rule, which these disclosure rules provide. It can carry the reports with the trust level `declared` and raise them once an auditor recomputes them.

Nested event log exercises are skipped so that an implementation cannot add events inside the admin's report. As for the off-ledger APIs of CIP-0056, there is no quorum rule for the reads of decentralised admins. We leave their statistics out instead of defining a quorum rule, because a quorum would need a protocol between the nodes that this CIP does not define. Responses are not signed, since the Ledger API offers no way to sign arbitrary data with the instrument admin's party keys. Verification is left to recomputation as above.

We keep the two APIs in one CIP because they share the listing in `supportedApis`, the ledger data rules, and the profiles, and because the exact mode of the statistics depends on which reads are listed. Account selection uses explicit parameters like `noProvider=true`, since HTTP clients and proxies often drop empty values like `provider=`.

## Backwards compatibility

This CIP is additive and opt-in. It adds no Daml interface and changes no contract or route. It needs no on-chain step and no change to Splice or SV nodes, so registries can use it once approved. Canton Coin stays on Scan. Clients that map `supportedApis` keys to Daml packages ignore unknown keys. A separate Splice pull request, which does not block the vote, proposes to describe `SupportedApis` in `token-metadata-v1.yaml` as "Map from the name of an API to the minor version supported. Names are Daml packages of the token standard, such as `splice-api-token-metadata-v1`, or off-ledger HTTP APIs defined by CIPs."

## Reference implementation

The draft OpenAPI definitions are [`statistics-v1.yaml`](open-api/statistics-v1.yaml) and [`public-reads-v1.yaml`](open-api/public-reads-v1.yaml). PixelPlex builds an open-source reference server for both APIs and maintains it for at least 12 months after its first release. A registry runs one deployment in its own infrastructure for all instrument admins on its participant. The server reads `supportedApis` from the registry's metadata endpoint, keeps one Ledger API subscription per admin party, and stores the active holdings, account balances at period ends, and account flow sums per period. By default it lists no key and publishes no statistics until the registry sets the period length.

## References

- [CIP-0056](https://github.com/canton-foundation/cips/blob/main/cip-0056/cip-0056.md) (Canton Network Token Standard) and [CIP-0112](https://github.com/canton-foundation/cips/blob/main/cip-0112/cip-0112.md) (Token Standard V2).
- [Token metadata API](https://github.com/hyperledger-labs/splice/blob/main/token-standard/splice-api-token-metadata-v1/openapi/token-metadata-v1.yaml).
- [JSON Ledger API](https://docs.digitalasset.com/build/3.5/explanations/json-api/index.html).
- [Canton Development Fund 2026-2028 roadmap](https://github.com/canton-foundation/canton-dev-fund/blob/main/2026-2028-strategic-roadmap.md), RFP-11 Public verifiability.
- [Canton Asset Data Feed proposal](https://github.com/canton-foundation/canton-dev-fund/blob/main/rfps/financial-markets-standards-verification/2026-10-Fairmint-canton-asset-data-feed.md).
- [FCSM Statistical Policy Working Paper 22](https://www.hhs.gov/sites/default/files/spwp22.pdf): statistical disclosure limitation methodology.
- [ABS Data Confidentiality Guide](https://www.abs.gov.au/about/data-services/data-confidentiality-guide/treating-aggregate-data): treating aggregate data.
- [NIST SP 800-226](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-226.pdf): evaluating differential privacy guarantees.

## Changelog

- 2026-11-23: Initial draft as "Token Registry Public Reads".
- 2026-12-21: Renamed to "Token Statistics and Public Reads". Added the statistics API with eight statistics, each turned on by its own key and published in fixed periodic reports under disclosure rules. Added the profiles Private, Aggregates, and Public, discovery through CNS, and an event log check. The three reads keep their paths, parameters, and fields. They now refuse the instrument admin, never publish history from before the listing, and need 30 days' public notice. The events key requires an event log that meets CIP-0112. Added two optional reads, the holder list and the activity of the instrument. Statistics for decentralised admins are out of scope.
