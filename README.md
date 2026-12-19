# Awesome-Mobile-Sync-Edge-Database

![Awesome Mobile Sync & Edge Database Banner](assets/banner.svg)

<a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
<a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
<a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>

## Top Mobile Sync & Edge Database Ecosystem 🚀

**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on Offline-First Mobile Sync, Local-First SQLite/CRDT Engines, Edge Databases & Real-Time Replication*  

**Last updated: December 2026**

---

This repository tracks notable **SaaS platforms** and **open-source projects** for **Mobile Sync & Edge Databases**. These systems embed lightweight databases directly onto iOS, Android, web, and IoT edge devices—delivering sub-millisecond local reads/writes, seamless offline operation, automatic conflict resolution (CRDTs, OT, or server-authoritative rebase), and bidirectional delta synchronization with cloud backends.

**Examples** include MongoDB Realm (Atlas Device Sync), Firebase, Supabase, PowerSync, ElectricSQL, Couchbase Mobile, AWS AppSync, Ditto, RxDB, and Convex (the category leaders).

**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosted Postgres-to-SQLite sync engines, CRDT SQLite extensions, React Native/Flutter offline databases, peer-to-peer mesh replication, and embeddable WASM databases — ideal for mobile developers, edge architects, and local-first software engineers.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

---

## 📊 Sector Overview & Market Dynamics

The **Mobile Sync & Edge Database** market is estimated at **$8-12B ARR (2026)**, driven by offline-first architecture adoption, edge computing growth, and local-first software movement. The sector is **moderately concentrated** — MongoDB, AWS, and Google (Firebase) dominate enterprise mindshare (~60% combined), while a vibrant mid-market (Supabase, Couchbase, Ditto, PowerSync, ElectricSQL, Convex) and a thriving open-source ecosystem prevent winner-take-all dynamics. CRDT-based sync and SQLite-on-the-edge are the key technical differentiators shaping the next wave.

---

## 🏢 SaaS/Hosted Platforms

Sorted by company valuation/revenue (descending). All pricing in USD.

| Product | Description | Pricing (Starting Tier) | Free Tier Limits | Company Size (Valuation/Revenue) |
|---------|-------------|------------------------|------------------|----------------------------------|
| **[MongoDB Atlas Device Sync](https://www.mongodb.com/atlas/device-sync)** | Mobile-first object database & cloud data platform enabling offline local persistence and reactive sync on iOS, Android, React Native. | **$58/mo** (M10 cluster, ~$0.08/hr); M0 free, M10+ pay-as-you-go | **M0 Free Forever**: 512 MB storage, shared RAM/vCPU, 1 cluster, 500 connections | **$2.94B TTM Revenue** (Public, NASDAQ: MDB, ~$25B market cap) |
| **[AWS AppSync](https://aws.amazon.com/appsync/)** | Managed serverless GraphQL/PubSub API with offline sync, local caching, delta conflict resolution via Amplify. | **$4.00/M** query ops, **$2.00/M** realtime updates, **$0.08/M** connection-minutes | **12-Month Free Tier**: 250K query/mod ops, 250K realtime updates, 600K connection-min/mo | **Part of AWS** ($37.6B Q1'26 revenue, 28% cloud share, $364B backlog) |
| **[Firebase Cloud Firestore](https://firebase.google.com/docs/firestore)** | Managed NoSQL with built-in mobile offline caching, local write queuing, real-time multi-device listeners. | **Pay-as-you-go**: $0.18/100K reads, $0.06/100K writes, $0.18/100K deletes, $0.12/GB egress | **Forever Free**: 1 GB storage, 50K reads/day, 20K writes/day, 20K deletes/day, 10 GB/mo egress | **Part of Google Cloud/Alphabet** ($2T+ market cap, Cloud ~$40B ARR) |
| **[Couchbase Mobile (Capella App Services)](https://www.couchbase.com/products/mobile/)** | Embedded NoSQL edge DB + cloud sync gateway with peer-to-peer multipeer replication & conflict resolution. | **~$0.30/hr** per node (Capella); flexible per-node pricing | **Forever Free**: 1 node, 8 GB RAM, SQL/key-value/vector/FT search, App Services for mobile sync | **$221M TTM Revenue** (Public, NASDAQ: BASE, ~$1.2B market cap) |
| **[Supabase](https://supabase.com)** | Managed PostgreSQL with Realtime WebSockets, RLS, official PowerSync/ElectricSQL/Brick integrations. | **$25/mo/project** (Pro), **$599/mo** (Team), Enterprise custom | **Forever Free**: 500 MB DB, 1 GB file storage, 2 GB bandwidth, 50 MB Realtime, 50K MAU auth | **$10.5B Valuation** (Jun'26 Series F), **~$170M ARR** (Nov'26), 500K+ paying customers |
| **[Ditto](https://ditto.live)** | Edge-native P2P CRDT database syncing mobile/edge devices over BLE, Wi-Fi Aware, LAN, cloud without internet. | **Free**, **Pro ~$0.15/device/mo**, Enterprise custom | **Forever Free**: 100 devices, 1 GB storage, 10 GB data transfer/mo | **$462M Valuation** (Mar'25), **$127M Total Funding** |
| **[Convex](https://convex.dev)** | Reactive backend-as-a-service with end-to-end TypeScript type safety, optimistic UI, real-time subscriptions. | **Free**, **Starter** (pay-go), **Pro $25/dev/mo**, **Business $2,500/mo min** | **Forever Free**: 1M function calls, 0.5 GB database, 1 GB file storage | **$59.6M Total Funding** ($57M Series B '21 + $24M '23), est. **$500M-1B Valuation** |
| **[PowerSync](https://www.powersync.com/)** | Managed sync layer replicating PostgreSQL/MongoDB/MySQL/SQL Server → client SQLite (Flutter, RN, Swift, Kotlin, Web). | **Free**, **Pro $49/mo**, **Team $299/mo**, Enterprise custom | **Forever Free**: 100 MB data synced/mo, 100 MB hosted, 10 peak concurrent connections | **Series A '17**, est. **$10-50M Valuation**, ~12 employees |
| **[ElectricSQL](https://electric-sql.com)** | Managed PostgreSQL logical-replication sync engine streaming partial "Shapes" into local clients with sub-ms reactivity. | **PAYG Free base**, **Pro $49/mo**, **Scale $299/mo**, Enterprise custom | **Forever Free**: 1M writes/mo, 30-day retention, unlimited reads/egress/fan-out | **Accelerator '23**, early stage, est. **<$50M Valuation** |
| **[RxDB Premium](https://rxdb.info/premium.html)** | Local-first reactive NoSQL JS database with turnkey replication plugins (GraphQL, CouchDB, Firestore, WebRTC, Supabase). | **Contact sales** (Premium plugins require license agreement) | **Core OSS Free** (Apache-2.0); **Premium**: 2 years free for side projects (single dev) | **Privately held**, revenue not disclosed |

---

## 🌟 Open-Source GitHub Projects

Sorted by GitHub_Stars (descending). Each badge links to the repo's stargazers page.

| Project | ⭐ GitHub_Stars | Description |
|---------|---------|-------------|
| **[RxDB](https://github.com/rxdb/rxdb)** [![GitHub_Stars](https://img.shields.io/github/stars/rxdb/rxdb?style=social&color=white)](https://github.com/rxdb/rxdb/stargazers) | 23,423 | Apache-2.0 reactive, offline-first NoSQL database for JavaScript, React Native, Capacitor, Electron backed by IndexedDB, SQLite, or OPFS. |
| **[Yjs](https://github.com/yjs/yjs)** [![GitHub_Stars](https://img.shields.io/github/stars/yjs/yjs?style=social&color=white)](https://github.com/yjs/yjs/stargazers) | 23,100 | High-performance CRDT framework for shared data types (Map, Array, Text) enabling peer-to-peer & client-server collaboration. |
| **[PouchDB](https://github.com/pouchdb/pouchdb)** [![GitHub_Stars](https://img.shields.io/github/stars/pouchdb/pouchdb?style=social&color=white)](https://github.com/pouchdb/pouchdb/stargazers) | 17,600 | Battle-tested JavaScript database inspired by CouchDB — stores data locally offline, syncs seamlessly with CouchDB-compatible servers. |
| **[libSQL](https://github.com/tursodatabase/libsql)** [![GitHub_Stars](https://img.shields.io/github/stars/tursodatabase/libsql?style=social&color=white)](https://github.com/tursodatabase/libsql/stargazers) | 17,466 | Open-source fork of SQLite engineered for embedded mobile/edge replicas, remote HTTP/WebSocket access, low-latency local-first reads. |
| **[PGlite](https://github.com/electric-sql/pglite)** [![GitHub_Stars](https://img.shields.io/github/stars/electric-sql/pglite?style=social&color=white)](https://github.com/electric-sql/pglite/stargazers) | 16,396 | Embeddable PostgreSQL compiled to WASM (3MB gzipped) with reactive live queries, multi-tab worker support, pgvector/PostGIS extensions. |
| **[GUN.js](https://github.com/amark/gun)** [![GitHub_Stars](https://img.shields.io/github/stars/amark/gun?style=social&color=white)](https://github.com/amark/gun/stargazers) | 19,200 | Decentralized P2P graph database with realtime sync, cryptographic security, WebRTC/IPFS transport — "Open Source Firebase". |
| **[WatermelonDB](https://github.com/Nozbe/WatermelonDB)** [![GitHub_Stars](https://img.shields.io/github/stars/Nozbe/WatermelonDB?style=social&color=white)](https://github.com/Nozbe/WatermelonDB/stargazers) | 11,796 | High-performance reactive DB on SQLite for React Native/Web — lazy loading scales to 100K+ records with instant startup. |
| **[ElectricSQL](https://github.com/electric-sql/electric)** [![GitHub_Stars](https://img.shields.io/github/stars/electric-sql/electric?style=social&color=white)](https://github.com/electric-sql/electric/stargazers) | 10,400 | Open-source Elixir-based PostgreSQL sync engine streaming logical replication over HTTP into local client stores & PGlite. |
| **[OrbitDB](https://github.com/orbitdb/orbitdb)** [![GitHub_Stars](https://img.shields.io/github/stars/orbitdb/orbitdb?style=social&color=white)](https://github.com/orbitdb/orbitdb/stargazers) | 8,800 | Serverless, distributed P2P database on IPFS + Libp2p — Merkle-CRDTs for conflict-free writes, eventually consistent. |
| **[Automerge](https://github.com/automerge/automerge)** [![GitHub_Stars](https://img.shields.io/github/stars/automerge/automerge?style=social&color=white)](https://github.com/automerge/automerge/stargazers) | 6,300 | JSON-like CRDT data structure for concurrent modification & automatic merging — local-first collaboration library. |
| **[Loro](https://github.com/loro-dev/loro)** [![GitHub_Stars](https://img.shields.io/github/stars/loro-dev/loro?style=social&color=white)](https://github.com/loro-dev/loro/stargazers) | 6,300 | Rust/WASM high-speed CRDTs with movable trees, lists, rich text, time-travel history — for Rust, JS, Swift, Python. |
| **[TinyBase](https://github.com/tinyplex/tinybase)** [![GitHub_Stars](https://img.shields.io/github/stars/tinyplex/tinybase?style=social&color=white)](https://github.com/tinyplex/tinybase/stargazers) | 5,223 | Lightweight reactive data store & CRDT sync engine for TS/JS — Expo SQLite, PGlite, IndexedDB, Yjs, WebSocket synchronizers. |
| **[cr-sqlite (VLCN)](https://github.com/vlcn-io/cr-sqlite)** [![GitHub_Stars](https://img.shields.io/github/stars/vlcn-io/cr-sqlite?style=social&color=white)](https://github.com/vlcn-io/cr-sqlite/stargazers) | 3,841 | C/Rust SQLite loadable extension adding CRDTs & multi-writer cell-level delta replication to standard SQLite. |
| **[Zero (Rocicorp)](https://github.com/rocicorp/mono)** [![GitHub_Stars](https://img.shields.io/github/stars/rocicorp/mono?style=social&color=white)](https://github.com/rocicorp/mono/stargazers) | 3,400 | Open-source general-purpose sync engine from Replicache creators — syncs PostgreSQL → client SQLite WASM with instant optimistic mutations. |
| **[Replicache](https://github.com/rocicorp/replicache)** [![GitHub_Stars](https://img.shields.io/github/stars/rocicorp/replicache?style=social&color=white)](https://github.com/rocicorp/replicache/stargazers) | 4,100 | Client-side sync framework for building real-time collaborative apps — optimistic UI, conflict resolution, works with any backend. |
| **[SQLSync](https://github.com/orbitinghail/sqlsync)** [![GitHub_Stars](https://img.shields.io/github/stars/orbitinghail/sqlsync?style=social&color=white)](https://github.com/orbitinghail/sqlsync/stargazers) | 2,900 | Rust collaborative offline-first wrapper around SQLite syncing app state between users, devices, edge workers. |
| **[Triplit](https://github.com/triplit/triplit)** [![GitHub_Stars](https://img.shields.io/github/stars/triplit/triplit?style=social&color=white)](https://github.com/triplit/triplit/stargazers) | 2,500 | Full-stack database & sync engine synchronizing structured data server↔browser/mobile in real time with pluggable SQLite/LevelDB storage. |
| **[Fireproof](https://github.com/fireproof-storage/fireproof)** [![GitHub_Stars](https://img.shields.io/github/stars/fireproof-storage/fireproof?style=social&color=white)](https://github.com/fireproof-storage/fireproof/stargazers) | 1,800 | Cryptographically verifiable embedded local-first document storage syncing over any S3/edge storage — git-like versioning. |
| **[LiveStore](https://github.com/livestorejs/livestore)** [![GitHub_Stars](https://img.shields.io/github/stars/livestorejs/livestore?style=social&color=white)](https://github.com/livestorejs/livestore/stargazers) | 1,500 | Next-gen event-sourced local-first state management framework powered by reactive SQLite & built-in sync engine. |
| **[Evolu](https://github.com/evoluhq/evolu)** [![GitHub_Stars](https://img.shields.io/github/stars/evoluhq/evolu?style=social&color=white)](https://github.com/evoluhq/evolu/stargazers) | 1,928 | Privacy-first, end-to-end encrypted local-first SQLite platform with typed schemas & CRDT sync for React, React Native, Expo. |
| **[Jazz](https://github.com/garden-co/jazz)** [![GitHub_Stars](https://img.shields.io/github/stars/garden-co/jazz?style=social&color=white)](https://github.com/garden-co/jazz/stargazers) | 275 | Distributed state & local-first sync framework with end-to-end encrypted collaborative values (`CoValues`) across mobile & web. |
| **[Loomabase](https://github.com/JustVugg/loomabase)** [![GitHub_Stars](https://img.shields.io/github/stars/JustVugg/loomabase?style=social&color=white)](https://github.com/JustVugg/loomabase/stargazers) | 92 | Rust offline-first sync engine connecting client SQLite ↔ PostgreSQL using column-level LWW CRDT registers & Lamport clocks. |
| **[Creeba](https://github.com/creeba/creeba)** [![GitHub_Stars](https://img.shields.io/github/stars/creeba/creeba?style=social&color=white)](https://github.com/creeba/creeba/stargazers) | 150 | TypeScript local-first P2P sync using `iroh` QUIC tunnels, mDNS discovery, Hybrid Logical Clocks (HLC) for Expo/Electron. |
| **[sqlite-sync](https://github.com/sqliteai/sqlite-sync)** [![GitHub_Stars](https://img.shields.io/github/stars/sqliteai/sqlite-sync?style=social&color=white)](https://github.com/sqliteai/sqlite-sync/stargazers) | 320 | CRDT-based offline-first sync extension for SQLite syncing local mobile/desktop/AI agent DBs with PostgreSQL, Supabase, SQLite Cloud. |
| **[AMPLI-SYNC](https://github.com/sqlite-sync/SQLite-sync.com)** [![GitHub_Stars](https://img.shields.io/github/stars/sqlite-sync/SQLite-sync.com?style=social&color=white)](https://github.com/sqlite-sync/SQLite-sync.com/stargazers) | 180 | Bidirectional offline-first data sync framework reconciling local edge/mobile SQLite with PostgreSQL, MySQL, MS SQL, Oracle. |

### 🔧 Additional Strong Open-Source Options (CRDT/Sync Engines)

| Project | ⭐ GitHub_Stars | Description |
|---------|---------|-------------|
| **[PowerSync Service & SDKs](https://github.com/powersync-ja/powersync)** [![GitHub_Stars](https://img.shields.io/github/stars/powersync-ja/powersync?style=social&color=white)](https://github.com/powersync-ja/powersync/stargazers) | 1,200 | Open-core sync engine (Apache-2.0) + client SDKs (Flutter, RN, Swift, Kotlin, JS) bi-directionally syncing Postgres/MongoDB/MySQL with SQLite. |
| **[SQLite Cloud](https://github.com/sqlite-cloud/sqlite-cloud)** [![GitHub_Stars](https://img.shields.io/github/stars/sqlite-cloud/sqlite-cloud?style=social&color=white)](https://github.com/sqlite-cloud/sqlite-cloud/stargazers) | 850 | Distributed SQLite with built-in replication, Raft consensus, and edge synchronization for mobile/IoT. |

**Frameworks for building custom systems**: Combine **PowerSync** or **ElectricSQL** with **PostgreSQL**, **WatermelonDB / Expo SQLite**, **cr-sqlite**, and **Yjs / Automerge** for a resilient, offline-first mobile and edge sync architecture.

---

## 🤝 How to Contribute

1. **Fork** the repo.
2. **Add/edit** entries in `README.md` (follow existing format).
3. **Include**: name, link, 1–2 sentence description, pricing/free tier (SaaS) or GitHub_Stars (OSS), and category.
4. **Submit PR** with a short explanation.

Star the repo ⭐ if you find it useful!

---

## ⚠️ Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- Mobile sync and edge databases storing sensitive user data on-device must enforce **SQLCipher / OS-level database encryption**, secure key storage (Keychain/Keystore), and server-side **Row-Level Security (RLS)**.
- Self-hosted open-source sync engines require careful **schema migration planning**, deterministic **conflict-resolution policies**, and **bandwidth-aware delta compaction**.

---

## 🌟 Star History

[![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-Mobile-Sync-Edge-Database&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-Mobile-Sync-Edge-Database&type=date&legend=top-left)
[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Mobile-Sync-Edge-Database&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Mobile-Sync-Edge-Database&type=date&legend=top-left)

---

## ❤️ Support

If you find this curated list helpful, please consider:

- ⭐ **Starring** this repository
- 🍴 **Forking** to create your own curated list
- 📢 **Sharing** with your network
- ☕ **Buying me a coffee** via [GitHub Sponsors](https://github.com/sponsors/ishandutta2007)

Thank you for your support! 🙏

---

*Made with ❤️ for the local-first & edge computing community* 🌍
