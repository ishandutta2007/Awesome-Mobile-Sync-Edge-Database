# Awesome-Mobile-Sync-Edge-Database

# Top Mobile Sync & Edge Database Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Offline-First Mobile Sync, Local-First SQLite/CRDT Engines, Edge Databases & Real-Time Replication*  
**Last updated: December 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Mobile Sync & Edge Databases**. These systems embed lightweight databases directly onto iOS, Android, web, and IoT edge devices—delivering sub-millisecond local reads/writes, seamless offline operation, automatic conflict resolution (CRDTs, OT, or server-authoritative rebase), and bidirectional delta synchronization with cloud backends.

**Examples** include MongoDB Realm (Atlas Device Sync), Firebase, Supabase, PowerSync, ElectricSQL, Couchbase Mobile, AWS AppSync, Ditto, RxDB, and Convex (the category leaders). 

**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosted Postgres-to-SQLite sync engines, CRDT SQLite extensions, React Native/Flutter offline databases, peer-to-peer mesh replication, and embeddable WASM databases — ideal for mobile developers, edge architects, and local-first software engineers.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[MongoDB Atlas & Realm SDKs](https://mongodb.com)**  
  Mobile-first object database and cloud data platform enabling offline local persistence and reactive data synchronization on iOS, Android, and React Native.

- **[Firebase Cloud Firestore & Realtime Database](https://google.com)**  
  Managed cloud NoSQL databases featuring built-in mobile offline caching, local write queuing, and real-time multi-device listeners.

- **[Supabase](https://supabase.com)**  
  Managed PostgreSQL platform with Realtime WebSocket subscriptions, Row-Level Security, and official integrations for PowerSync, ElectricSQL, and Brick offline sync.

- **[PowerSync Cloud](https://www.powersync.com/)**  
  Managed sync layer replicating PostgreSQL, MongoDB, MySQL, and SQL Server data into client-side SQLite for Flutter, React Native, Swift, Kotlin, and web apps.

- **[ElectricSQL Cloud](https://electric-sql.com)**  
  Managed PostgreSQL logical-replication sync engine streaming partial data ("Shapes") into local web and mobile clients with sub-millisecond reactivity.

- **[Couchbase Mobile (Capella App Services & Couchbase Lite)](https://couchbase.com)**  
  Embedded NoSQL edge database and cloud sync gateway supporting peer-to-peer multipeer replication and conflict resolution across mobile and IoT devices.

- **[AWS AppSync](https://amazon.com)**  
  Managed serverless GraphQL and Pub/Sub API service featuring offline data sync, local caching, and automated delta conflict resolution via AWS Amplify.

- **[Ditto](https://ditto.live)**  
  Edge-native peer-to-peer CRDT database synchronizing mobile and edge devices directly over Bluetooth LE, Wi-Fi Aware, LAN, and cloud without internet connectivity.

- **[RxDB (Premium Plugins & Replication)](https://rxdb.info)**  
  Local-first reactive NoSQL JavaScript database offering turnkey replication plugins for GraphQL, CouchDB, Firestore, WebRTC P2P, and Supabase.

- **[Convex](https://convex.dev)**  
  Reactive backend-as-a-service platform providing end-to-end TypeScript type safety, optimistic UI updates, and real-time query subscriptions.

## Open-Source GitHub Projects

- **[PowerSync Service & Client SDKs](https://github.com)**  
  Open-source sync engine and Apache-2.0 client SDKs (Flutter, React Native, Swift, Kotlin, JS) bi-directionally syncing Postgres, MongoDB, and MySQL with local SQLite.

- **[ElectricSQL](https://github.com)**  
  Open-source Elixir-based PostgreSQL sync engine streaming logical replication changes over HTTP into local client stores and PGlite.

- **[WatermelonDB](https://github.com)**  
  High-performance reactive database framework built on SQLite for React Native and web apps, engineered to scale to tens of thousands of records with lazy loading.

- **[RxDB (Core)](https://github.com)**  
  Apache-2.0 reactive, offline-first NoSQL database for JavaScript, React Native, Capacitor, and Electron backed by IndexedDB, SQLite, or OPFS.

- **[Zero (Rocicorp)](https://github.com)**  
  Open-source general-purpose sync engine from the creators of Replicache syncing PostgreSQL into client-side SQLite WASM with instant optimistic mutations.

- **[Triplit](https://github.com)**  
  Open-source full-stack database and sync engine synchronizing structured data between server and browser/mobile clients in real time with pluggable SQLite/LevelDB storage.

- **[cr-sqlite (Vulcan / VLCN)](https://github.com)**  
  C/Rust SQLite loadable extension adding Conflict-Free Replicated Data Types (CRDTs) and multi-writer cell-level delta replication to standard SQLite databases.

- **[sqlite-sync (SQLite AI)](https://github.com/sqliteai/sqlite-sync)**  
  CRDT-based offline-first sync extension for SQLite synchronizing local mobile, desktop, and AI agent databases with PostgreSQL, Supabase, or SQLite Cloud.

- **[PouchDB](https://github.com)**  
  Battle-tested open-source JavaScript database inspired by Apache CouchDB that stores data locally while offline and syncs seamlessly with CouchDB-compatible servers.

- **[libSQL](https://github.com)**  
  Open-source fork of SQLite engineered for embedded mobile/edge replicas, remote HTTP/WebSocket access, and low-latency local-first reads.

- **[PGlite](https://github.com)**  
  Embeddable PostgreSQL compiled to WebAssembly (WASM) with reactive live queries, multi-tab worker support, and local persistence for edge and mobile web apps.

- **[TinyBase](https://github.com)**  
  Lightweight reactive data store and CRDT sync engine for TypeScript/JavaScript supporting Expo SQLite, PGlite, IndexedDB, Yjs, and WebSocket synchronizers.

- **[LiveStore](https://github.com)**  
  Next-generation event-sourced local-first state management framework powered by reactive SQLite and a built-in sync engine.

- **[Jazz](https://github.com)**  
  Open-source distributed state and local-first sync framework providing end-to-end encrypted collaborative values (`CoValues`) across mobile and web.

- **[Evolu](https://github.com)**  
  Privacy-first, end-to-end encrypted local-first SQLite platform with typed schemas and CRDT sync for React, React Native, and Expo.

- **[Loomabase](https://github.com/JustVugg/loomabase)**  
  Rust-based offline-first synchronization engine connecting client SQLite databases with PostgreSQL using column-level LWW CRDT registers and Lamport clocks.

- **[SQLSync](https://github.com/orbitinghail/sqlsync)**  
  Rust collaborative offline-first wrapper around SQLite synchronizing application state between users, devices, and edge workers.

- **[AMPLI-SYNC (SQLite-Sync)](https://github.com/sqlite-sync/SQLite-sync.com)**  
  Open-source bidirectional offline-first data sync framework reconciling local edge/mobile SQLite databases with PostgreSQL, MySQL, MS SQL, and Oracle.

### Additional Strong Open-Source Options

- **[Automerge](https://github.com)** and **[Yjs](https://github.com)** for high-performance JSON/text CRDT engines powering offline peer-to-peer and mobile collaboration.
- **[Loro](https://github.com)** for Rust/WASM high-speed CRDTs supporting movable trees, lists, rich text, and time-travel history.
- **[GUN.js](https://github.com)** and **[OrbitDB](https://github.com)** for decentralized peer-to-peer graph and Merkle-CRDT databases over WebRTC/IPFS.
- **[Fireproof](https://github.com)** for cryptographically verifiable, embedded local-first document storage syncing over any S3 or edge storage.
- **[creeba](https://github.com)** for TypeScript local-first P2P sync using `iroh` QUIC tunnels, mDNS discovery, and Hybrid Logical Clocks (HLC) for Expo/Electron.

**Frameworks for building custom systems**: Combine **PowerSync** or **ElectricSQL** with **PostgreSQL**, **WatermelonDB / Expo SQLite**, **cr-sqlite**, and **Yjs / Automerge** for a resilient, offline-first mobile and edge sync architecture.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- Mobile sync and edge databases storing sensitive user data on-device must enforce SQLCipher / OS-level database encryption, secure key storage (Keychain/Keystore), and server-side Row-Level Security (RLS).
- Self-hosted open-source sync engines require careful schema migration planning, deterministic conflict-resolution policies, and bandwidth-aware delta compaction.

---
