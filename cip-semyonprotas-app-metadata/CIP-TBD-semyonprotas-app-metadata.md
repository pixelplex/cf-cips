# CIP-XXXX: Package Lists and Audit Attestations for Daml Applications

<pre>
  CIP: ?
  Layer: Applications
  Title: Package Lists and Audit Attestations for Daml Applications
  Author:
   Semyon Protas (PixelPlex)
   Yury Korzun (PixelPlex)
   Uladzislaŭ Dzemidovich (PixelPlex)
   David Richards (Digital Asset)
  Status: Draft
  Type: Standards Track
  Created: 2026-02-27
  License: CC0-1.0
  Requires: Canton Network Credentials (https://github.com/canton-foundation/cips/pull/204)
</pre>

## Abstract

This CIP defines what Daml app providers and security auditors publish, and where, so that node operators can decide which packages to vet.

An app publishes its package list: the package ids it needs, where to download the `.dar` files, and optionally a reference to a package provider whose list it uses. An auditor publishes a signed attestation for each package it audited. Both live as files in Git repositories that the publisher controls. The publisher's party points at its repository through a self-published credential in the Canton Credential Registry, so a client goes from a party to its packages and attestations without a hand-maintained mapping.

The CIP defines what these files mean and what publishers commit to. How a node operator turns them into the vetting state of its participant is the operator's own policy.

## Copyright

This CIP is licensed under CC0-1.0: [Creative Commons CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/)

## Specification

This CIP uses credential, claim, Credential Lookup API, BFT reads, last-write-wins and Canton Credential Registry as defined in the [Canton Network Credentials CIP](https://github.com/canton-foundation/cips/pull/204). `cip-xxxx` stands for the number this CIP receives.

### Roles

- **App provider**: an organization that builds and runs a Daml app.
- **App instance party**: the party an app runs under and is known by, such as the `instrumentAdmin` of a token registry or the operator party of a trading venue. It publishes the package list of its app. One app provider may run several instances, and one instance may use packages built by someone else.
- **Package provider**: a party that publishes a package list for packages that other apps use, such as the provider of a shared token registry. An app instance party refers to it instead of listing these packages itself. A party can be both an app instance party and a package provider.
- **Security auditor**: a firm or team that reviews Daml packages and publishes attestations under its party.
- **Node operator**: whoever runs a validator node and sets the vetting state of its participant.
- **App user**: a person or organization that uses an app through a party hosted on a node, and delegates authority to the app in the contracts it signs.
- **Client**: any software that reads the published data, such as a node operator's tooling or a wallet.

A party that publishes under this CIP is called a publisher.

### Security Goal

A package is safe to vet if it does not abuse the authority that app users delegated to it in the contracts they signed: its choices do not act on a user's behalf beyond what the user agreed to. Any change to a package can add a choice that abuses an existing delegation. For this reason an attestation applies to exactly one package id, and an upgrade needs a new attestation, usually a delta audit of the new sources against the previously audited ones.

### Conventions

**Package ids.** A package id is the 64-character lowercase hexadecimal id of a Daml package. It is the hash of the package, and it is the identifier a participant vets. A client that downloads a `.dar` recomputes the ids of the packages in it from the archive bytes and does not rely on any id it was given.

**Repositories.** A publisher keeps its files on one branch of a Git repository that is served over `https`. The repository SHOULD be readable without authentication. Package ids and attestations carry no secrets: package ids are visible in the topology state of every participant that vets them.

**Credentials.** A publisher names its repository in a self-published credential: issuer and holder are both the publisher, and the subject is unset. The Canton Credential Registry creates such a record only with the publisher's authorization, so only the publisher can say where its files are.

**Lookup.** A client looks up property `p` of publisher `X` by the Credential Lookup API query `(p, X, X)` with `effectiveOnly = true`, using a BFT read, and takes the first returned record, as described in the Credentials CIP. A client MAY instead take the claim value for a party from its own configuration, for example on a network where no registry runs yet.

**Registries.** On a private synchronizer, any registry that implements the Credentials CIP takes the place of the Canton Credential Registry.

**JSON.** Claim values and files of this CIP are JSON. Their [JSON Schemas](#json-schemas) are part of this CIP. `schema_version` has the form `<major>.<minor>`; this CIP defines `1.0`. A minor version only adds optional fields; a major version may change or remove fields.

### Package Lists

#### Package List Claim

A publisher points at its package list with one claim:

| Property | Value |
| --- | --- |
| `cip-xxxx/package-list` | JSON object, see below |

```json
{"repository":"https://github.com/example-app/package-lists.git","branch":"main","path":"mainnet/package-list.json"}
```

- `repository` is the `https` URL of the Git repository.
- `branch` is optional; without it the client reads the default branch of the repository.
- `path` is optional: the path of the list file in the repository, relative to its root. Without it the file is `package-list.json`.

Each network has its own registry, so a publisher that runs on several networks keeps one file per network and names the right one in the credential of each network.

#### Package List File

```json
{
  "schema_version": "1.0",
  "dar_source": {
    "oci_repository": "registry.example.com/example-app/dars"
  },
  "docs_url": "https://docs.example-app.com/integration",
  "security_contact": "mailto:security@example-app.com",
  "lists": [
    {
      "packages": [
        "c208d7ead1e4e9b610fc2054d0bf00716144ad444011bce0b02dcd6cd0cb8a23",
        "5a58024e2cc488ca9e0c952ec7ef41da3a1ed0a78ba23bacd819e5b30afb5546"
      ]
    },
    {
      "valid_from": "2026-04-01T00:00:00Z",
      "packages": [
        "91eb1f7fb8b3f417368fd592c454b010a6ee83938589319cfe113427a6c9efc2",
        "5a58024e2cc488ca9e0c952ec7ef41da3a1ed0a78ba23bacd819e5b30afb5546"
      ],
      "upgrade_notes_url": "https://docs.example-app.com/upgrades/2026-04"
    },
    {
      "subject": "USDX",
      "packages": [],
      "packages_from": {
        "party": "registry-provider::1220aac0502ffc169efe6958f269a677b521416573b04682e84cec6d7146cbaea84c",
        "subject": "registry-v1"
      }
    }
  ]
}
```

- `dar_source` says where the `.dar` files of the listed packages are, see [Downloading Packages](#downloading-packages). It is required when any list has packages.
- `docs_url` is optional: the app's documentation for integrators.
- `security_contact` is optional: a `mailto:` or `https` URI for reporting security problems.
- `lists` holds one or more lists. Each list has:
  - `packages`: the package ids, each at most once, in no particular order. It MAY be empty only in a list that has `packages_from`.
  - `subject`: optional, see [Subjects](#subjects).
  - `valid_from`: optional, the time from which the list applies. A list without it applies from the start.
  - `packages_from`: optional, a reference to a [package provider](#package-provider).
  - `upgrade_notes_url`: optional, notes on the changes that this list introduces.

No two lists have the same subject and the same `valid_from`.

#### Subjects

A list without a subject covers the whole app instance. A list with a subject covers one part of it, for example one instrument of a token registry or one pool of an exchange. A subject is any non-empty string chosen by the publisher.

Only parts whose packages differ from the list without a subject need their own list. A package provider can use subjects for its package sets, so that an app refers only to the set it uses.

#### Effective List

At time `t`, the effective list of a subject `s` is the list with subject `s` whose `valid_from` is the latest one not after `t`. If there is no such list, or no subject is given, the effective list is the list without a subject chosen the same way. A client never combines the lists of two subjects.

A list whose `valid_from` lies after the time of reading is an announced change. It becomes the effective list at its `valid_from`.

#### Package Provider

A list MAY name a package provider in `packages_from`: its `party`, and optionally the `subject` of the provider's list. The provider's list is the effective list for that subject, or for no subject if it is absent, in the file that the provider's own `cip-xxxx/package-list` claim points at. The package set of the app is its own list together with the provider's list. A client ignores `packages_from` in a provider's list, so at most two parties decide the package set of an app.

#### Downloading Packages

`dar_source` has one of two forms:

- `{"oci_repository": "<registry>/<repository>"}`: the `.dar` that contains package `<id>` is the OCI artifact tagged `<id>` in that repository. The artifact has one layer, which is the `.dar` file.
- `{"url_template": "https://…/{packageId}…"}`: replacing `{packageId}` with a package id gives the URL of a `.dar` that contains it. The URL MAY redirect.

The `.dar` for a package contains it as its main package or as a dependency. The same `.dar` MAY be served for all the packages it contains. The publisher MAY require authentication for downloads; how a client gets access, for example with a token from the publisher, is outside this CIP.

#### Meaning of a List

The effective list of a publisher and subject states:

1. the packages the app needs from the list's `valid_from` on, including the packages that its active contracts still use;
2. that a package which leaves the list is no longer needed by the app.

Packages the app depends on that are in no list are packages of the Daml standard library, packages of a Splice release (as listed in `daml/dars.lock` of that release), and packages that define no templates and no interfaces.

If an app publishes no list, nothing follows about the packages it needs.

#### Obligations of Publishers

A publisher:

1. lists every package that the app needs and that is not covered by the provider it refers to or by the exceptions above;
2. takes each package name from one list: its own, or that of the provider it refers to, never both;
3. lists under a package name only packages that are compatible upgrades of each other under Daml smart contract upgrades, across all its lists and with every other list that carries the name;
4. describes any change that integrators must act on at the `upgrade_notes_url` of the list that introduces it;
5. serves the `.dar` of every listed package from its `dar_source`.

Without rules 2 and 3, two lists could carry different packages with the same name that are not upgrades of each other, and a participant that hosts parties of both apps rejects the second one.

#### Publishing Changes

1. A publisher changes its lists by pushing a commit to its branch. It does not rewrite the history of the branch.
2. To announce a change at time `T`, the publisher adds a list with `valid_from = T`. It SHOULD do so as soon as `T` is known, and at least 14 days before `T`. To cancel an announced change, it removes that list again.
3. Once a list is effective, the publisher MAY remove the earlier lists of the same subject.
4. To move its files, the publisher updates its credential to the new location.
5. To stop publishing, the publisher archives its credential.

The credential record expires in the registry after a free period of 90 days, unless the publisher renews it or pays for a longer lease.

#### Reading a List

To find the package set of an app instance party `P` and an optional subject `s` at time `t`, a client:

1. Looks up `cip-xxxx/package-list` of `P`. The value must match its schema.
2. Fetches the branch from the repository and reads the list file at its latest commit. The file must match its schema.
3. If it fetched the branch before, checks that the new commit descends from the one it read last. If not, the history was rewritten: the client keeps what it had and reports the problem.
4. Picks the [effective list](#effective-list) for `s` at `t`.
5. If the list has `packages_from`, finds the provider's list in the same way.
6. Downloads, for each listed package not yet found in a downloaded `.dar`, the `.dar` from the `dar_source` of the file that lists it, and recomputes the ids of all packages in it. A `.dar` that does not contain the package it was fetched for is discarded.

If the claim, the repository or the file cannot be read, the client keeps what it read before and reports the problem.

Which lists a node operator follows, which attestations it requires, and when it vets and unvets is up to its own policy.

#### Token Registries

For a token on CIP-0056, CIP-0112 or both, the app instance party is the instrument's admin party `instrumentAdmin`, and the subject is the instrument id `InstrumentId.id`. A wallet or exchange that receives a holding finds the token's packages by reading the list of `instrumentAdmin` with subject `InstrumentId.id`. Registries that run on a shared registry implementation, such as the DA Utility Registry, refer to its provider's list.

### Audit Attestations

An audit is published as a short attestation document, bound to one package and signed by the auditor. The full audit report is a separate document in any format. It stays under the terms agreed between the app provider and the auditor and may be private; the attestation binds to it by hash, so a report that is disclosed later can be checked against it.

#### Auditor Claim

An auditor points at its attestations and names its signing keys with one claim:

| Property | Value |
| --- | --- |
| `cip-xxxx/audit-attestations` | JSON object, see below |

```json
{"repository":"https://github.com/security-auditor/attestations.git","branch":"main","path":"attestations","keys":["ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIMfacNKR1bZjjTiUFeo1rz7LqddxfrEMeFKZXi4f/rX2"]}
```

- `repository` and `branch` are as in the [package list claim](#package-list-claim).
- `path` is optional: the directory that holds the attestations, relative to the root of the repository. Without it the directory is `attestations`.
- `keys` lists the public keys that sign the auditor's files, in OpenSSH format. Supported types are `ssh-ed25519` and `ecdsa-sha2-nistp256`, including their hardware-backed `sk-` variants.

#### Attestation Files

For each package it attested, the auditor keeps two files in the directory:

```
attestations/
├── c208d7ead1e4e9b610fc2054d0bf00716144ad444011bce0b02dcd6cd0cb8a23.json
├── c208d7ead1e4e9b610fc2054d0bf00716144ad444011bce0b02dcd6cd0cb8a23.json.sig
└── …
```

`<package id>.json` holds an [attestation document](#attestation-document) or a [revocation](#revoking-an-attestation). `<package id>.json.sig` is a detached SSH signature of the exact bytes of that file with the namespace `canton-audit-attestation`, made with one of the keys in the auditor's claim. A signature over the exact bytes needs no JSON canonicalization, and `ssh-keygen` creates and checks it:

```
ssh-keygen -Y sign -f <private key> -n canton-audit-attestation <package id>.json
```

A file without a valid signature is ignored.

#### Attestation Document

```json
{
  "schema_version": "1.0",
  "package_id": "c208d7ead1e4e9b610fc2054d0bf00716144ad444011bce0b02dcd6cd0cb8a23",
  "dar_sha256": "d799e1750bce6099daa996049a318e78f8b424e4e091268012fc3dc111b7a4cb",
  "audit_type": "delta",
  "previous_audit": {
    "package_id": "67fac2f853bce8dbf0b9817bb5ba7c59f10e8120b7c808696f7010e5f0c8a791"
  },
  "audit_completion_date": "2026-02-26T00:00:00Z",
  "reviewed_source": {
    "source_sha256": "6a1b9102373f3999a0f10ff604d25b49a8c72a1b82abd94fd7b9b271b6fa5b4d",
    "repository": "https://github.com/app-provider/sources",
    "revision": "972ea9108ec365a84a00665eda13ffab473965b6",
    "build_verifier": {
      "name": "Example Build Verifier",
      "url": "https://build-verifier.example.com"
    }
  },
  "daml_sdk_version": "3.3.0",
  "daml_lf_version": "2.1",
  "scope": ["Splice.Amulet", "Splice.AmuletRules"],
  "out_of_scope": ["Splice.Testing"],
  "trust_assumptions": ["The DSO party acts honestly"],
  "dependencies": [
    {
      "package_id": "5a58024e2cc488ca9e0c952ec7ef41da3a1ed0a78ba23bacd819e5b30afb5546",
      "coverage": "usage_reviewed",
      "notes": "Calls into splice-util were reviewed; the package itself was not"
    }
  ],
  "severity_scale": {
    "id": "auditor-scale-v1",
    "levels": ["critical", "high", "medium", "low", "informational"],
    "methodology_url": "https://auditor.example.com/methodology"
  },
  "findings_summary": [
    { "severity": "high", "open": 0, "resolved": 2, "accepted_risk": 1 },
    { "severity": "medium", "open": 1, "resolved": 3, "accepted_risk": 0 }
  ],
  "open_critical_high": [],
  "accepted_risks": [
    { "finding_id": "F-03", "severity": "high", "description": "The DSO party can change fees without a delay" }
  ],
  "privileged_roles": [
    { "role": "DSO party", "capabilities": ["Can change fee configuration", "Can archive any Amulet rules contract"] }
  ],
  "upgrade_rights": {
    "upgradable_by": ["DSO party"],
    "description": "New versions are activated by a DSO governance vote"
  },
  "status": "passed",
  "full_report": {
    "sha256": "a9568fe1dc033085bdc52bcee1d5d1bc826dab02080b6d6175c6b52e545f7175",
    "disclosure_policy": "embargoed",
    "embargoed_until": "2026-06-01T00:00:00Z",
    "url": "https://auditor.example.com/reports/splice-amulet-0.1.16.pdf"
  },
  "extensions": {}
}
```

Field rules:

- **`package_id`** is the package the attestation applies to, and equals the name of the file that holds the document. Any code change produces a new package id and needs a new attestation.
- **`dar_sha256`** is optional: the SHA-256 of the `.dar` the auditor received. It tells which file was audited, but a client matches attestations by package id, as the same package can be shipped in `.dar` files that differ byte for byte.
- **`audit_type`** is `full` or `delta`. A delta audit reviews the changes from a previously audited package and references it in `previous_audit`, with `auditor` set to the party of the earlier auditor when that is a different party.
- **`reviewed_source`** is optional. When present, the auditor states that the source with this [source tree hash](#source-tree-hash) is what it reviewed and that it produces `package_id`. `repository` and `revision` may be omitted when the source is private. `build_verifier` optionally names an external system that rebuilds the package from this source; this CIP does not define how it verifies the build.
- **`scope`**, **`out_of_scope`** and **`trust_assumptions`** list what was reviewed, what was not, and what the auditor assumed.
- **`dependencies`** lists dependency packages with `coverage`: `in_scope` (reviewed as part of the audit), `usage_reviewed` (the way the package uses it was reviewed, the dependency itself was not) or `not_reviewed`. This does not endorse a dependency.
- **`severity_scale`** is required. Every severity value in the document uses a level from this scale, and `methodology_url` explains it.
- **`findings_summary`** is required. It gives, for each severity level, the number of findings that are open, resolved, or accepted as a risk.
- **`open_critical_high`** optionally lists open findings at the two highest levels. An auditor may omit it to avoid disclosing a vulnerability before it is fixed; the counts in `findings_summary` are always present.
- **`accepted_risks`** lists findings the app provider accepted without a fix.
- **`privileged_roles`** and **`upgrade_rights`** describe which parties have powers beyond those of ordinary users, and who can publish an upgrade of the package.
- **`status`** is optional: `passed`, `conditionally_passed` or `failed`. Auditors that do not issue a verdict leave it out.
- **`full_report`** binds the attestation to the full report by its SHA-256. `disclosure_policy` is `public`, `private` or `embargoed` (with `embargoed_until`). `url` is required for `public` and may be given for the other policies once the report is available.

The schema rejects fields it does not define. Any additional data goes into the `extensions` object, keyed by a namespace chosen by the auditor, such as its DNS name.

#### Source Tree Hash

`source_sha256` is computed so that it can be reproduced with standard tools:

1. Take `daml.yaml` and every file under the project's `source` directory, with paths relative to the project root and `/` as the separator.
2. For each file, write a line `<sha256 of the file contents in lowercase hex>  <path>` (two spaces, as printed by `sha256sum`).
3. Sort the lines by path in byte order and join them with `\n`, ending with a final `\n`.
4. `source_sha256` is the SHA-256 of that text, in lowercase hex.

#### Revoking an Attestation

An attestation does not expire. An auditor that later finds a serious problem in a package it attested replaces the file of that package with a signed revocation:

```json
{"schema_version":"1.0","package_id":"c208d7ead1e4e9b610fc2054d0bf00716144ad444011bce0b02dcd6cd0cb8a23","revoked":{"date":"2026-04-01T00:00:00Z","reason":"A critical finding was found after the attestation was published"}}
```

#### Keys

The keys in the auditor's claim are the ones a client accepts. To rotate a key, the auditor adds the new key to its claim, signs its files again with it, and then removes the old key. A compromised key is removed at once: every signature made with it is then rejected, and the auditor signs the affected files again with another key.

The credential record expires in the registry after a free period of 90 days, unless the auditor renews it or pays for a longer lease. A client MAY keep using keys it read before the record expired, and SHOULD report that they are no longer published.

#### Reading Attestations

To find the attestation of auditor `A` for package `pkg`, a client:

1. Looks up `cip-xxxx/audit-attestations` of `A`. The value must match its schema.
2. Fetches the branch, with the same history check as for [package lists](#reading-a-list), and reads `<path>/<pkg>.json` and its signature.
3. Checks the signature with the keys of the claim, for example by writing them to an `allowed_signers` file with the party of `A` as the principal:

   ```
   ssh-keygen -Y verify -f allowed_signers -I <party of A> -n canton-audit-attestation -s <pkg>.json.sig < <pkg>.json
   ```

4. If the file is a revocation, the package has no valid attestation from `A`. Otherwise checks that the document is valid against its schema, that its `package_id` equals `pkg`, and, when the full report is available, that the report's SHA-256 equals `full_report.sha256`.

Which auditor parties a client trusts, and which findings it accepts, is up to the client. How an auditor makes its party known, for example on its website, is outside this CIP.

### JSON Schemas

| Schema | Describes |
| --- | --- |
| `schemas/package-list-claim.schema.json` | value of `cip-xxxx/package-list` |
| `schemas/package-list.schema.json` | package list file |
| `schemas/auditor-claim.schema.json` | value of `cip-xxxx/audit-attestations` |
| `schemas/audit-attestation.schema.json` | attestation document |
| `schemas/attestation-revocation.schema.json` | revocation of an attestation |

The schemas use JSON Schema draft-07. `examples/valid/<schema>/` holds files that each schema must accept, and `examples/invalid/<schema>/` holds files that it must reject; each invalid file breaks one rule, named in its file name. `tests/validate.py` checks both sets and the JSON examples in this document:

```
pip install -r tests/requirements.txt
python3 tests/validate.py
```

## Motivation

A node can use a Daml app only after its participant has vetted the app's packages. Today app providers and token issuers send `.dar` files to each node operator and integrator by direct message, and announce upgrades the same way. Every integration and every upgrade repeats this work. Many apps also run on the same shared packages, so each release of a shared package has to reach every integrator through every app that uses it.

Digital Asset discussed this with wallet providers, retail and enterprise, who run their own validator nodes. They are concerned about vetting a package that harms their app users, who could then sign malicious transactions without knowing it, and they want to know that the code they vet is the code that was audited. They called out "version hell": the sparse matrix of compatible versions across composed apps, and how dependencies are handled. And loading `.dar` files onto validators and keeping up with new versions takes manual work that they want automated.

Node operators stand between app providers and app users. They set the vetting state of their participants so that their users can use as many benign apps as possible, with a low chance of exposure to a malicious one. To do that efficiently, they need from app providers the packages each app needs and when that changes, and from auditors statements about which exact package was audited, with what scope and result, in a form they can check.

## Rationale

### Why Git Repositories Behind a Credential

- Publishers can start today. A Git repository costs nothing to set up, and until a registry runs on a network, operators configure the location for each party they follow. When the registry is available, the credential replaces that configuration and nothing else changes.
- Git gives review, history and protected branches, which app providers and auditors already use for their code. A change of several lists, or the announcement of a release, is one commit.
- The files have no size limit, and a publisher keeps one registry record however many lists, subjects and attestations it has. That record changes only when the files move.
- Apps and auditors are known by parties: an operator chooses apps by party, and a wallet finds a token's packages from the admin party in the holding. The credential ties a party to its files, only the party can change it, and clients read it with BFT reads.
- The files stay the same if their location later moves, for example into the topology state as previewed in [dev-fund#1370](https://github.com/canton-foundation/canton-dev-fund/pull/1370).

### Why App Instances and Package Providers

The party an app runs under is often not the organization that builds its packages. Many token registries run the same registry implementation under different admin parties. If every admin had to list the shared packages, each release of the implementation would have to be republished by every admin, on whatever notice they get. A package provider publishes them once, with its own announcements, and every instance that refers to it follows.

### Why `.dar` Files by Package Id

Vetting is by package id, so a list names package ids, and a client needs the `.dar` for each of them. An OCI tag or a URL per package id gives that without a separate index. Many app providers share `.dar` files only with authenticated clients; OCI registries support this and are already used by `dpm`. Package registries such as [dev-fund#533](https://github.com/canton-foundation/canton-dev-fund/pull/533) can serve as a `dar_source`.

### Trust Model

The client trusts the publisher of a list and whoever the publisher lets push to its branch. For a token it already trusts the publisher, as the admin party issues the token. A package provider is trusted only when the publisher names it. The client trusts the registry's nodes as a group through BFT reads, not one by one. It does not trust the hosts of `.dar` files: it recomputes the package ids and drops any file that does not contain the package it was fetched for, so a broken host can delay an update but not change the code.

A repository host can serve an older state of a branch or withhold a commit. The history check detects a rewritten branch, but not a withheld commit. Whoever can push to the branch can add a package to a list; a node operator that requires attestations from auditors it trusts still does not vet that package without one. Attestations are signed, so a compromised repository of an auditor can hide an attestation or a revocation, but cannot forge one.

### Why Signed Attestations with Keys in a Credential

An attestation is a file, so an auditor keeps any number of them without a registry record for each, and they do not expire. The signature makes the file independent of where it is stored, so it can also be copied to a package registry. The keys are bound to the auditor's party through its credential: the registry records who published them and when, and removing a compromised key reaches every client through the registry rather than through a repository that could withhold it.

### Why Attestations Do Not Expire

An audit covers a specific state of the code, and a calendar date does not change that code. Every code change produces a new package id, so an attestation never applies to code it did not cover. Upgrades are covered by a new attestation, usually a delta audit. Problems found later are handled by revocation.

### Why an Attestation Instead of the Full Report

App providers often require audit reports to stay confidential or to be redacted, and publishing open findings before they are fixed can expose users. The attestation carries what a node operator needs to decide, and binds to the full report by hash so that the report can be checked whenever it is disclosed.

### Why No Single Audit Template

The attestation fixes the fields a node operator needs, but not how findings are written. Auditors differ in expertise and methodology, and findings should follow the risks of each package. Each attestation states its severity scale and links to its methodology, so that a rating can be read against its scale.

### Alternatives Considered

- **Lists and attestations as credential claims.** Lists could be claim values and each attestation a claim with the package id as subject. This needs the registry to accept large claim values, and one record for every subject and for every attestation, each of which expires and has to be renewed. It also leaves operators without a way to start before a registry runs on their network.
- **A repository without a credential.** Operators would keep a mapping from parties to repositories by hand, and nobody could tell whether a repository really belongs to the party it claims to serve.
- **Auditor keys in a package registry.** Keys could be bound to auditors by the identity system of a package registry. This binds the auditor to a key rather than a party, and leaves key revocation to the repository's protection against withheld updates.
- **Package metadata files.** Name, version and dependencies of a package are in its `.dar`, and the list is tied to the publisher's party by its credential, so a separate signed metadata file adds nothing a node operator needs. Descriptive metadata for people is left to package registries.

## Backwards Compatibility

This CIP is additive and opt-in per publisher. It changes no existing CIP, interface or API. Apps and packages that publish nothing under it remain usable; node operators then have no published list or attestation to base their decisions on.

## Reference Implementation

- `schemas/`, `examples/` and `tests/` in this directory define and test the JSON files.
- Tooling for node operators is built under [dev-fund#606](https://github.com/canton-foundation/canton-dev-fund/pull/606). It reads the lists and attestations of the app instance and auditor parties an operator configures, applies the operator's policy, and plans and applies uploads and vetting changes after the operator approves them.
- A publisher tool and a client library for package lists are proposed in [dev-fund#1116](https://github.com/canton-foundation/canton-dev-fund/pull/1116).

Links will be added here when they are published.

## Changelog

* **2026-03-05:** Initial draft.
* **2026-12-09:** Revision after review: small required core with extensions, signed audit attestations with revocation, target vetting states, JSON Schemas with examples and tests.
* **2026-12-21:** Package lists and signed attestations are published in Git and found through credentials; the package list format of [cips#305](https://github.com/canton-foundation/cips/pull/305) is merged into this CIP.
