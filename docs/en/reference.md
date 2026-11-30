<!-- SPDX-License-Identifier: CC-BY-SA-4.0 -->
# Chris — Scope and architecture

> ChrisSystem reference document, translated from the French version validated by the maintainer on 30/11/2026. The French version is authoritative: [../fr/reference.md](../fr/reference.md).
> Text licensed under CC BY-SA 4.0; code examples under Apache-2.0 (see [LICENSES/](../../LICENSES/)).

## Purpose and status

This document sets the scope, architecture, licence, permission model and environments of the platform. It is the reference that AI agents (Claude) and contributors follow to code, test, publish and update the server.

- **Status**: draft v0.1, to be validated by the maintainer. Choices marked "Proposed" become "Decided" once settled in the Open decisions section.
- **Destination**: once validated, this content will be moved into the public GitHub repository (`docs/` folder) and maintained there. The repository does not exist yet.
- **Project name**: Chris (decided, D1), declined as ChrisServer, ChrisApp and ChrisOS (see Names). This document also uses "the platform" to refer to the whole.
- **Priority rule**: in case of conflict, this document prevails over an agent's habits. A decision that contradicts it first goes through an update of the document (ADR, see Rules for AI agents).
- **Source**: OKR "Mes OKRs", objective O3 Tech environment, KR1 to KR10.

## Vision and scope

Chris is a private, open source, self-hostable digital space: anyone installs it on their VPS or on any device meant to become a server, stores their data there and exposes it to their devices, their applications and an AI, under their control. It serves its maintainer first, then opens up to other users and to teams.

### Names

Decided by the maintainer (30/11/2026). Technical identifiers (repositories, images, packages, commands) use these names in lowercase: `chrisserver`, `chrisapp`, `chrisos`.

| Name | Refers to |
| --- | --- |
| Chris | The project and the brand; display name of the applications on devices |
| ChrisServer | The self-hostable server application (API, workers, web interface), main subject of this document |
| ChrisApp | The minimal native client application (iPhone, iPad, Android, Mac, Linux, Windows), displayed as "Chris" |
| ChrisOS | The future operating system, out of the scope of this document |
| ChrisSystem | The whole system: the OS, the servers, the apps, the interfaces |

### First target applications

Priority set by the maintainer (30/11/2026): first build the system able to host these applications. The applications themselves will be coded later with Claude, once the environment is operational. They are described here, in the maintainer's words, so that the system is designed accordingly.

1. **Instant messaging**: messages and voice notes, automatic transcription of voice notes, read by the AI. Any decision made by voice in a conversation can trigger an action of the native AI on the system.
2. **Meeting notes**: continuous listening to a meeting, real-time transcription, detection of who is speaking and, at the start of the meeting, if possible of who is present (with the option to ask a present member who is there). Ideally, direct voice interaction with the AI, without going through text, and the AI can display elements on a screen to answer. This is the native AI, possibly reinforced by an external spoken AI model.
3. **Contact and relationship management**: tracking of exchanges, automatic summary of meetings and digital exchanges, and spoken report to the system for in-person exchanges.

### Requirements expressed by the maintainer (30/11/2026)

These points are decisions or wishes of the maintainer, reproduced as stated. They take precedence over the technical proposals in the rest of the document as long as those are not validated.

**Hosting and devices**

- Starting server: a Linux VPS.
- ChrisServer must also install on: Mac, iPhone, a future Internet box created in partnership with Internet service providers, Raspberry Pi, NAS, and much more powerful cloud servers, notably for companies.
- The interface code must run on phones, computers and any device that serves as an interface and is connected to the server.
- No domain name for Chris yet.

**Authentication**

- As simple and as secure as possible.
- Each user chooses their methods, including the most common ones: Apple account, Google account, authentication key (passkey) stored in a password manager.
- Several authentication levels depending on the sensitivity of the data and actions; levels to be defined together.
- No password by default (possible option); magic links generated at each login and sent by email are appreciated.
- Devices are nomadic, interchangeable and shared within the community: the "trusted device" is not a default option, only a choice for those who keep a device for a long time.
- The system must handle the case of another person who uses the profile and knows the code; Face ID is safer than a code and must not be at the same level.
- Flexible levels: each user chooses which methods they associate with which level, according to the sensitivity of their data.
- Level 4 can involve trusted people, not only in companies.
- Applications inherit the security level of the digital space: authentication is managed at the level of the space, not of the application, to remove friction.

**Login, space creation and onboarding**

- Login must be as simple as possible, without friction.
- Mobile and iPad app: login by QR code by default (generated on the computer to add a new device); other options via Apple or Google account; the server is found automatically (discovery mechanism to be defined).
- Web version: the user types the address of their server (domain name or subdomain), then authenticates with their usual method, by default their passkey.
- Creating a digital space: an account creation flow, to be defined together, limited to the strict minimum needed to create the space.
- Onboarding afterwards, once the space is operational: set everything up, connect to one's accounts, give the necessary information, import or sync one's data, install one's first applications or a snapshot for a quick setup.
- A ChrisApp connects to many accounts of several users and manages connections to multiple servers: personal space, groups, communities, companies, associations, services, providers, etc.
- Chris directory: optional, used by default in the "simple" configuration; it contains the strict minimum to associate a user account with its server. This data is confidential and secured; the user can update or remove it. An "advanced" configuration, chosen in the user space, is fully autonomous: the server address is typed by hand.
- The mobile ChrisApp asks for access to a phone feature only when it really needs it. A section in the settings lets the user unlock all permissions at once, if they wish.
- Login screen of the native ChrisApps: the simple configuration is shown by default, with the common authentication methods (Apple, Google, QR code, others). An "advanced mode" button lets the user type the server address and log in without any third party.

**Search and AI access to data**

- The user chooses what is accessible to search and what is accessible to the AI, as simply as possible (for example by categories).
- Four access levels: Public, Private (accessible locally), Secure, Vault. The Vault requires authentication level 3 (two-factor authentication).

**Sharing and permissions**

- Model inspired by shared documents such as Google Docs: owner, server where the data is hosted, who has the right to do what, based on common practices.

**Built-in AI**

- An efficient and precise local AI for small tasks.
- When more power is needed, call to an external AI through an API; the local AI first anonymises the data if necessary (names and numbers encrypted, decrypted when the answer comes back).
- Ability to install all existing AI models, with an internal list describing which model suits what; the local AI chooses the tools according to the need.
- A service, internal or external, handles billing and payment for the use of external AIs.

**AI actions**

- By default, when the AI wants to act (for example after a decision made by voice), it makes an action proposal in a notification centre or in the conversation, visible only to the user concerned.
- The user can define default authorisation rules, predefined processes and pipelines (what to do in which case) and authorisation templates.
- Snapshots by default, with the option to share a snapshot.

**Meetings and voice**

- In-person and video meetings.
- A feature that checks each participant's consent before recording, for example through a spoken answer.
- Transcription and voice AI must be able to run on any machine; the host chooses among their usual options (by default) or new options (through an app store or another means).

**Messaging and relationships (ideal configuration in the long run)**

- Messaging exchanges with all channels: WhatsApp, Telegram, Signal, social network messaging, emails (Google, Microsoft, other providers, IMAP).
- Groups, communities, channels; good handling of very active discussions, with summaries in notifications generated by the local AI when something important needs to be known.
- Relationship tracking: replies on the contact's preferred channels, emails, calendar (shared events), contacts, documents, polls, etc.

**Production pipeline**

- Secure and frictionless: the maintainer gives instructions to Claude in the Claude application; as soon as the changes are implemented, verified and secured, they are pushed to the server and become the new version.
- Evolution without making applications unavailable during their updates.
- Themes chosen by each user, applied throughout the environment and interchangeable.
- The system must make it easy to create new applications and improve quickly.
- A local version runs in Claude to check features before pushing to the server.
- Claude tests each piece of code with fictitious data. At each change, only the potentially affected tests are run; the full suite runs from time to time and before any public release.
- The maintainer's server runs a development version, from a non-public GitHub repository, ahead of the public version.
- Pre-releases run on the server with fictitious data, awaiting validation and verification.
- Each user chooses their update level, up to the maximum level (beta or nightly).
- Start with a few applications in the browser before creating the native apps.

**Languages and documentation**

- The repository documentation is written in all the official languages of the application, if possible with built-in translation, and automatic translation for languages not yet supported.
- Other languages are planned later; adding a language must be simple.

**Ecosystem and business model**

- Chris does not sell the use of the system; it sells products inside it, notably the use of resources and billing for AI models.
- In the long run, a user will be able to put their device on a resource marketplace and be paid for its use.
- An app store dedicated to ChrisSystem, with several validation levels, shows the apps that other users have just published.
- A Git forge specific to Chris is planned soon, with the desired features.
- At first, the administrator of a server adds users (user spaces) by invitation, and limits the usage of each space: resources, storage, etc.
- User data in applications: as much as possible, it is stored in the user's digital space. When an app stores data on its publisher's servers, the user remains its owner and can delete it on their side without asking permission from the platform or the publisher.
- Data kept by a publisher for regulatory or technical reasons: only the strict minimum. The user has a direct link to this data and sees at the publisher what is kept, its state and its expiry date.

### Version 0.1 (in scope)

Version 0.1 delivers the foundation on which everything else relies, without rich business features.

| Block | v0.1 content | KR |
| --- | --- | --- |
| Installation | One command installs the server on a Linux VPS (amd64 or arm64) with automatic HTTPS | KR2 |
| Accounts | Creation of the owner account, passwordless login by default, invitations | KR1, KR3 |
| Spaces | One personal space per user; structure ready for team spaces | KR1, KR10 |
| Data | Profile, identity, contacts, files; API to read and write them | KR3 |
| Permissions | Complete rights model enforced server-side, audit log | KR1 |
| Interface | Responsive web application, French and English | KR5 |
| Operations | Versioned updates, automatic migrations, local backup before each update | KR2, KR8 |

### Out of scope for v0.1

These topics are planned in the architecture but delivered later (see Roadmap): workers on the user's machines, external resources and anonymisation, third-party installable applications, built-in AI, remote backups, multi-device failover, desktop and mobile clients, federation between servers, ChrisOS.

### What the platform is not

- Not a service hosted by a third party: no data leaves the server without explicit permission.
- Not a clone of an existing product: it integrates open building blocks (storage, authentication) rather than reinventing them.

## Guiding principles

Seven principles, validated by the maintainer, settle the cases this document does not foresee.

1. **Data sovereignty**: the user owns their data, can export everything in open formats (JSON, CSV, vCard, raw files) and delete everything.
2. **Deny by default**: no access without explicit permission, for a human, an application, a device or the AI.
3. **Everything is logged**: every write produces an event in an append-only log. This log is used for auditing, rollback (KR7) and synchronisation (KR9).
4. **Simple to host**: a server must run on a VPS with 2 vCPUs and 4 GB of RAM, with no mandatory external service.
5. **Multilingual from the first line**: no visible text is hard-coded; French and English ship together.
6. **API first**: the web interface, native clients, applications and the AI go through the same public, documented API. No direct database access.
7. **Readable by an AI agent**: explicit conventions, automated tests, written decisions (ADR). An agent must be able to pick up the work without oral context.

## Architecture

Validated by the maintainer (30/11/2026): a Rust core, web interfaces in TypeScript and applications as isolated modules. ChrisServer remains a single program split into modules, in two editions: ChrisServer (PostgreSQL, large servers) and ChrisServer Lite (SQLite, small devices). The Status column shows what is validated.

> Diagram "Architecture: clients, server, storage": present in the original document, not yet reproduced in Markdown.

Business modules ask the permission engine for every access before touching PostgreSQL or storage; no client reaches the database directly.

### Components

| Component | Role | Choice | Status |
| --- | --- | --- | --- |
| ChrisServer core | Storage, permissions, synchronisation, local AI; one codebase for all devices | Rust | Validated |
| Interfaces | Display in the browser, on phone, on computer, in ChrisApp | Web, TypeScript, React | Validated |
| Applications | Created easily, installed and updated without stopping the system or the other apps | Isolated modules (WebAssembly) with a web interface | Validated |
| Database | Accounts, spaces, resources, rights, metadata | PostgreSQL (ChrisServer), SQLite (ChrisServer Lite) | Validated |
| File storage | Files stored by content (hash), on several servers chosen by the user, movable between their servers; versioning chosen per folder or file; backup levels 1, 2, 3 depending on the desired security | Local disk or S3-compatible storage; details to be defined | Validated |
| Background jobs | Thumbnails, indexing, sending, backups | Queue managed in the database | Validated |
| Change log | Audit, AI rollback, snapshots, synchronisation | Append-only log, unique sortable identifiers | Validated |
| Entry point | Automatic HTTPS | Caddy (replaceable if needed) | Validated |
| Permission engine | Decides every access | A single check function + safety net in the database | Validated |
| Themes | Theme chosen by the user, applied to the whole environment | Design tokens inherited by all apps, unless an app imposes its own theme (branding) | Validated |

### Why these choices

- **Rust for the core**: fast, memory-efficient, avoids an entire family of security flaws, and runs on all target devices (VPS, Mac, iPhone, box, Raspberry Pi, NAS, large servers). Its strict compiler helps Claude detect its mistakes. Trade-off: slower to write.
- **Web interfaces**: a single interface codebase displayed everywhere, including in ChrisApp.
- **Applications as isolated modules**: an app can neither read outside its rights nor bring the system down; it is replaced hot.
- **Two editions**: PostgreSQL for large servers, embedded SQLite for small devices that cannot run a database server.
- **A single program split into modules**: simple to install, back up and update.

### Basic data model

- **User**: a human account, its authentication methods, its preferred language.
- **Space**: data container. Type `personnel` (one per user) or `groupe` (team, project, company). A space can inherit resources shared by another (KR10).
- **Resource**: any data, typed (`profil`, `contact`, `fichier`, `dossier`, `base`, `enregistrement`). Each resource has a ULID identifier, an owning space, an optional parent and metadata.
- **Actor**: who acts. A user, a device, an application or an AI agent.
- **Right**: an actor can perform an action on a resource (details in the next section).
- **Event**: who did what, when, on which resource, with the state before and after.

### Repository structure

To be redefined with the validated stack (Rust and TypeScript); the new structure will be submitted to the maintainer before being written here.

## Permission model and security

Validated by the maintainer (30/11/2026): a relationship-based model (inspired by Zanzibar) where every access resolves to "does this actor have this right on this resource, directly or by inheritance?". With a single rule it covers humans, devices, applications (KR6), the AI (KR7) and team spaces (KR10).

### The four notions

| Notion | Values | Note |
| --- | --- | --- |
| Actor | user, device, application, AI agent, group | An application or the AI always acts on behalf of a user, never beyond their rights |
| Action | `lire` (read), `créer` (create), `modifier` (update), `supprimer` (delete), `partager` (share), `administrer` (administer) | `partager` lets one grant others at most one's own rights |
| Scope | a space, a resource type within a space, a specific resource, a field | The "field" grain is for sensitive profile data (address, identity number) |
| Condition | expiry date, trusted device, network, number of uses | Optional |

### Resolution rules

1. Deny by default.
2. The owner of a space has all rights on its resources.
3. Rights flow down: a right on a folder applies to its content, a right on a space applies to its resources.
4. An explicit denial overrides any authorisation.
5. Effective right of an application or the AI = intersection of its authorisations and the rights of the user it acts for.

### Predefined roles

Validated: roles modelled on shared documents such as Google Docs. Roles are bundles of rights, not separate logic: Owner, Editor, Commenter, Viewer, plus Administrator for team spaces. Each piece of data has a single owner (a person or a space) and is hosted on that owner's server. Sharing with a person, a group or by link (open or restricted to Chris accounts, with optional expiry); options: forbid resharing, downloading or copying, transfer ownership, see who viewed or changed what. A guest from another server accesses remotely; offline copy only if the owner allows it. The user can also give trusted people access to certain types of data.

### Consent of applications and the AI

An application declares in its manifest the data types and actions it needs. At installation, the user grants or refuses each request, then can restrict it to specific resources. The AI agent follows the same mechanism: its writes carry its identity in the log and remain undoable.

### Implementation

- Every check goes through a single function `can(actor, action, resource)` of the `permissions` module. No other module decides on an access.
- PostgreSQL Row-Level Security adds a safety net: a query that forgets the check returns nothing from another space.
- Every denial and every change of rights is logged.

### Baseline security

- Authentication (maintainer): methods chosen by the user, including Apple account, Google account, passkeys and magic links generated at each login and sent by email; password only as an option, never by default. Authentication levels being defined.
- Encryption: TLS everywhere; disk encryption at rest recommended at installation; client-side encrypted backups (KR8).
- Secrets: never in the repository; `.env` file generated at installation, permissions 600.
- Vulnerability reporting: `SECURITY.md` file with a dedicated address and a response time.
- Data access levels (maintainer): Public, Private (accessible locally), Secure, Vault. The Vault is only accessible with authentication level 3 (two-factor authentication). Detailed definitions in progress (D6).

### Authentication levels

Validated by the maintainer (30/11/2026). Each method has a strength, each level requires a minimum strength. Authentication is managed at the level of the digital space: an application asks the space for the required level and inherits it, without managing login itself.

| Level | Requirement | Example uses |
| --- | --- | --- |
| 1. Everyday access | One method of choice: email magic link, Apple, Google, passkey (password as an option only). On a shared device, the session closes when the person leaves or after a short inactivity | Messages, notes, contacts |
| 2. Proven presence | A method that proves the presence of the person, not just knowledge of a code: Face ID or equivalent on their own phone, physical key | Secure data, sharing outside Chris, installing an app, rights given to the AI |
| 3. Two-factor authentication | Two methods of different kinds | Vault, full export, change of login methods |
| 4. Trusted people | Level 3 + approval of people chosen by the user (for example 2 out of 3) | Account recovery, total deletion, actions the user designates |

- Everyone has their own phone: Face ID and equivalents are used to start with; other methods and devices will be added later. Each member has at least one secure way to authenticate.
- The user chooses which methods they associate with each level and which level protects each data category and each action. They can raise a level freely; to lower it, the system shows an alert and asks for confirmation at the higher level.
- "Trusted device" (long session): an option for those who keep a device for a long time, never by default.

### Data access levels

Validated by the maintainer (30/11/2026). Each piece of data belongs to a category (Personal, Work, Family, Health, Finances, Identity…), and each category receives a default level, changeable for a folder or an item; the content of a folder inherits it.

| Level | Search | Local AI | External AI | Opening |
| --- | --- | --- | --- | --- |
| Public | Yes | Yes | Yes, after anonymisation if needed | According to shares |
| Private | Yes | Yes | No, nothing leaves the server | Level 1 |
| Secure | Titles only | On explicit request | No | Level 2 |
| Vault | No | No | No | Level 3; encrypted data |

## Open source licence

Decided by the maintainer (30/11/2026): **AGPL-3.0-or-later** for ChrisServer; **Apache-2.0** for the development kit and for applications installable on servers, so that the community can develop its apps and fork freely. The native apps (ChrisApp) are not published in a public repository at first. Chris does not sell the use of the system itself: it sells products inside it (use of resources, billing for AI models…). Documentation under CC BY-SA 4.0, with the code examples in the documentation under Apache-2.0 so that they can be freely reused.

| Licence | Effect | For | Against |
| --- | --- | --- | --- |
| AGPL-3.0 (proposed) | Strong copyleft, including for network use | Improvements come back to the community; model of Nextcloud, Mastodon, Immich | Some companies avoid it |
| MPL-2.0 | Per-file copyleft | Compromise, easier integration into proprietary code | A host can close what it adds around it |
| Apache-2.0 | Permissive, with patent clause | Maximum adoption | No protection against a closed takeover |

- Contributions (decided): a certification line in each contribution (DCO), without a copyright assignment agreement. Each contributor remains the owner of their code; Chris will not be able to change licence without the agreement of each of them.
- Each source file carries an SPDX header indicating its licence.
- Dependencies: only compatible licences (MIT, BSD, Apache-2.0, ISC, MPL-2.0, LGPL). An automatic check blocks the others.

## French and English internationalisation

French and English are two native languages, shipped together in every release: no feature is merged if one of the two translations is missing. The architecture accepts other languages without code changes.

### Interface texts

- Proposed library: i18next with the ICU MessageFormat (plurals, genders, variables).
- Catalogues in `packages/i18n/locales/fr/*.json` and `packages/i18n/locales/en/*.json`, one file per domain (`common`, `auth`, `files`…).
- Semantic keys in English, dot-separated: `files.upload.button`. Never the sentence itself as the key.
- No visible text hard-coded in the code: a lint rule blocks it.
- The CI checks that both catalogues have exactly the same keys and the same variables.
- TypeScript types are generated from the French catalogue: an unknown key is a compilation error.

### Formats and language

- Dates, numbers, currencies and lists go through the `Intl` API of the browser or Node, never through manual formatting.
- Chosen language: account preference, otherwise browser language, otherwise French.
- The server stores dates in UTC and the user's time zone in their profile.
- The interface already supports right-to-left writing (CSS logical properties), so as not to block Arabic or Hebrew later.

### API and server messages

- The API returns stable error codes (`PERMISSION_DENIED`) with their parameters; the client translates them.
- Emails and notifications sent by the server use the same catalogues, in the recipient's language.
- Technical logs remain in English, for tooling.

### User content

User data is not translated. Full-text search indexes each piece of content with the dictionary of its detected language (French or English).

## Environments, release and update

Code is written and tested in Claude sessions, validated by GitHub CI, published as versioned container images, then installed on the servers. No production server compiles code.

> Diagram "Delivery cycle: from code to production": present in the original document, not yet reproduced in Markdown.

A red CI sends the work back to the Claude session; only a tagged and published version reaches pre-production then production.

### The four environments

| Environment | Where | Data | Use |
| --- | --- | --- | --- |
| Local | Claude session: Claude app on the Mac (built-in browser, the maintainer clicks themselves) or cloud session (Claude tests and sends screenshots) | Fictitious | Code, run the affected tests, check features before pushing |
| Automated tests | On each change, in the private repository | Ephemeral database | Affected tests on each change; full suite from time to time and before any public release |
| Pre-release | The maintainer's server, temporary instance | Fictitious | Validation and verification before becoming the development version |
| Development | The maintainer's server (VPS) | Real | Version from the private repository, ahead of the public version |
| Public | Other users' servers | Real | Versions published from the public repository |

Two GitHub repositories (validated): a private repository where development happens, and the public repository that receives each published version. A Git forge specific to Chris will replace GitHub later.

### Developing in Claude

- The repository contains a `CLAUDE.md` that points to this document and lists the build, test and translation-check commands (to be defined with the Rust and TypeScript stack).
- A session start script installs the dependencies and starts the database in Claude's environment.
- Agents never touch the development version or the public version directly: everything goes through a change request.

### Tests

- Unit and integration: Rust test tooling for the core, with a real database, PostgreSQL and SQLite (no database mocking).
- End to end: Playwright on the web interface, in French and in English.
- Permissions: a dedicated suite checks each resolution rule, including denials.
- Threshold: every pull request adds or updates the tests for the code it changes.

### Publishing a version

- Semantic versions (`1.4.2`). Commits in the Conventional Commits format; the changelog and the number are produced automatically.
- A `vX.Y.Z` tag triggers the build of multi-architecture images (amd64, arm64), signed, published on the GitHub registry (ghcr.io).
- Three channels: Stable, Latest, Beta (in French: Stable, Récente, Bêta).

### Installing and updating a server

- Installation: a script downloads the files from `deploy/`, generates the secrets, asks for the domain name and starts Docker Compose. Prerequisites: Linux with Docker, 2 vCPUs, 4 GB of RAM, a domain name.
- Update: `chrisserver update` command that backs up the database, downloads the new image, applies the migrations, checks the health of the service and rolls back to the previous version on failure.
- Migrations: always forward, compatible with the previous version for one version (add, migrate, then remove in the next version).
- Automatic updates: each user chooses one of the three levels (Stable, Latest, Beta).
- Monitoring: `/healthz` health endpoint, JSON logs, optional Prometheus metrics.

## Rules for AI agents

An agent working on the repository follows these rules without exception; they will be copied into `CLAUDE.md`.

1. Read this document and the ADRs in `docs/adr/` before any architecture change.
2. One task = one branch = one pull request, small and focused on a single topic.
3. Never push to `main`, never merge one's own pull request without the maintainer's agreement.
4. Every visible text goes through the `fr` and `en` catalogues, added in the same pull request.
5. Every data read or write goes through `can()`; never a query that bypasses the `permissions` module.
6. Every schema change goes through a versioned migration, tested in both directions of compatibility.
7. Lint, the tests affected by the change and the translation check pass before opening the change request.
8. Never disable or ignore a test to make the CI pass.
9. No secret, token or real personal data in the code, tests, logs or commits.
10. Every added dependency is justified in the pull request (need, licence, maintenance).
11. A decision that changes this document is first written as an ADR (context, decision, consequences), then this document is updated.
12. Language: commit messages, code and comments in English for the community; reference documentation according to D7.

## Native clients and app stores

Decided (maintainer, 30/11/2026): each App Store-type platform provides a Chris application, a minimal native application published in its store, which only serves to authenticate and connect to the right server. The modules and the interface are then served by the server as web content (HTML, CSS, JavaScript) and displayed in the application. A new feature thus arrives with the server update, without a new version in the stores.

### What the native application does

- Choose the server: typing the address, scanning a QR code shown by the web interface, or discovery on the local network. Several servers possible (personal, team).
- Authenticate: passkey or OAuth 2.1 with PKCE in the system browser; tokens stored in the system keychain.
- Display the server interface in a web view, checking that the server is indeed the chosen one.
- Provide what the web does not do well: push notifications, sharing from other apps, biometrics, access to photos and files, background sync, minimal offline mode.

### What the stores allow

The stores forbid downloading native code after installation, but accept web content loaded from a server. This approach therefore respects their rules, on two conditions: the application provides real native value, and it neither buys nor sells digital content outside their payment system.

| Platform | Distribution | Additional code after installation | Point of attention |
| --- | --- | --- | --- |
| iPhone, iPad | App Store | Web only (WebKit) | An app that only wraps a website can be rejected: the native features above justify it |
| Android | Google Play; F-Droid and direct APK as an option | Web only on Play | F-Droid suits an open source project well |
| Mac | Mac App Store | Web only, sandboxed application | No installation of system components |
| Mac | Outside the store, signed with Developer ID and notarised | Additional components possible, also signed | Required for a worker agent or a local server (KR4, KR9) |
| Linux | Flathub, Snap, AppImage, .deb and .rpm packages | Free; Flatpak permissions to declare | No editorial review |
| Windows | Microsoft Store or signed installer | Free outside the store | Later |

### Consequences for the architecture

- A single proposed native codebase: Tauri 2, which targets iOS, Android, macOS, Windows and Linux and reuses the web interface.
- The web interface is designed for mobile and touch from v0.1, since it will be the apps' interface.
- The server exposes a versioned bridge between the web interface and native features (notifications, files, biometrics). A recent interface must detect an old app and do without it cleanly.
- Features that require installed native code (worker agent, server on a Mac) go through the notarised out-of-store version and through Linux packages.
- Licence (decided): ChrisApp is not published in a public repository at first; the development kit is under Apache-2.0, because the App Store terms are considered incompatible with the GPL and AGPL (see D3).
- Developer accounts needed: Apple Developer Program (USD 99 per year) and Google Play Console (USD 25 one-off).

## Roadmap KR3 to KR10

KR3 to KR10 are added in phases on top of the v0.1 foundation, with no dates set at this stage. The last column shows what the foundation already prepares, to avoid a redesign.

| Phase | KR | Content | Already prepared by the foundation |
| --- | --- | --- | --- |
| 1 | KR3 | Personal databases (user-defined tables), import of contacts and files, full multi-user | `base` type in JSONB, personal spaces, invitations |
| 1 | KR8 | Automatic encrypted backups to a disk, another server or S3 storage; restore tested every month | Backup before update, content-addressed files |
| 2 | KR5 | ChrisApp, minimal native app (Tauri 2), displaying the server interface: Mac first, then iPhone, iPad, Android, Linux and Windows (see Native clients) | Public API, TypeScript SDK, responsive web interface |
| 2 | KR4 | Lightweight agent installed on the computer, the phone or another VPS; it runs tasks and exposes its resources. Missions to external resources, with anonymisation of the data sent | `appareil` (device) actor, job queue, per-resource rights |
| 3 | KR7 | Built-in AI: reads and changes data within its rights; every action logged and undoable | `agent IA` actor, log with state before and after |
| 3 | KR6 | Installable applications with manifest, per-data consent, catalogue | Consent model, SDK, OAuth 2.1 |
| 4 | KR10 | Company, project, team spaces that inherit the data shared by their members | `groupe` spaces, rights inheritance, roles |
| 4 | KR9 | Multi-device continuity: replica on a second device, failover if the main server goes down | Ordered event log, collision-free ULID identifiers |

The proposed order puts backups (KR8) in phase 1: as soon as real data is stored, losing it becomes the first risk.

Decided by the maintainer (30/11/2026): start with a few applications in the browser, then create the native apps. Backups remain in phase 1.

## Open decisions

All decisions in this table are settled by the maintainer (30/11/2026); nothing blocks the creation of the repositories any more. Documentation licence and contribution sign-off are settled too (see Licence).

| No. | Question | Recommendation | Status |
| --- | --- | --- | --- |
| D1 | Project and repository name | Chris: ChrisServer (server), ChrisApp (native app, displayed Chris), ChrisOS (future OS) | Decided |
| D2 | Code licence | AGPL-3.0-or-later, contributions under DCO | Decided |
| D3 | Licence of the client SDK and native apps | Apache-2.0 for the development kit and apps installable on servers; ChrisApp not published in a public repository at first | Decided |
| D4 | Technical stack | Rust core, web interfaces in TypeScript (React), apps as isolated modules; PostgreSQL and SQLite (Lite) | Decided |
| D5 | Pre-production on the VPS | Pre-releases on the server with fictitious data, awaiting validation | Decided |
| D6 | End-to-end encryption | Replaced by the access levels Public, Private, Secure, Vault; definitions in progress | Decided |
| D7 | Language of the repository documentation | All official languages of the application, built-in translation if possible, automatic translation for the others (maintainer) | Decided |
| D8 | Code host | Two GitHub repositories (private for development, public for releases); no mirror; Chris's own Git forge later | Decided |
| D9 | Opening to other users | Users added on invitation by the admin, with per-space limits (resources, storage…) set by the admin | Decided |

## Glossary

| Term | Definition |
| --- | --- |
| ADR | Architecture Decision Record: short record of a decision, its context and its consequences |
| AGPL | Open source licence that requires publishing modifications, including when the software is offered as an online service |
| Device | User's machine connected to the server (computer, phone, another VPS) |
| DCO | Developer Certificate of Origin: the contributor certifies with a line in the commit that they have the right to submit their code |
| Space | Data container, personal or group |
| Event log | Append-only trace of all writes, with the state before and after |
| Passkey | Passwordless login credential, based on WebAuthn |
| Resource | Any stored data: profile, contact, file, database, record |
| Row-Level Security | PostgreSQL mechanism that filters the visible rows according to the user of the query |
| Actor | Who acts: user, device, application or AI agent |
| ULID | Unique identifier sortable by date, generatable on any device without collision |
