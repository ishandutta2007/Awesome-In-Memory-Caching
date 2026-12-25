# Awesome-In-Memory-Caching

# Top In-Memory Caching Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Distributed Sub-Millisecond Key-Value Caches, Multi-Threaded Redis-Compatible Engines, In-Process Application Caches & HTTP/Edge Caching Proxies*  
**Last updated: December 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **In-Memory Caching**. These systems store frequently accessed database query results, API responses, user sessions, feature flags, and rate-limiting counters directly in system RAM—delivering sub-millisecond read/write latency, intelligent eviction policies (LRU, LFU, TinyLFU, SIEVE), cluster sharding, and pub/sub cache invalidation.

**Examples** include Oracle Cache (Oracle Coherence / OCI Cache), Redis Cloud, Memcached (Managed Cloud), Dragonfly Cloud, Hazelcast Viridian, Momento Cache, Upstash, Amazon ElastiCache, Azure Cache for Redis, and Aerospike (the category leaders). 

**Open-source emphasis**: This section is heavily expanded with every major active project for distributed Redis/Memcached-compatible cache servers (`Valkey`, `Dragonfly`, `Garnet`, `KeyDB`, `Memcached`, `Apache Kvrocks`), distributed in-memory data grids (`Hazelcast`, `Apache Ignite`, `Apache Geode`), in-process JVM/Go/Rust/Python memory caches (`Caffeine`, `Moka`, `Ristretto`, `BigCache`, `groupcache`, `cachetools`), and HTTP/API reverse-proxy caches (`Varnish Cache`, `Caddy`, `NGINX`) — ideal for backend architects, SREs, high-concurrency web developers, and open-source builders.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Oracle Cache (OCI Cache & Oracle Coherence)](https://oracle.com)**  
  Fully managed in-memory caching service built on Valkey/Redis alongside Oracle Coherence distributed data grid for low-latency session, query, and microservice caching.

- **[Redis Cloud (Redis Enterprise)](https://redis.io)**  
  Managed cloud in-memory caching and data platform offering Active-Active geo-replication, sub-millisecond SLA latency, auto-tiering to flash, and JSON/Vector/Search modules.

- **[Dragonfly Cloud](https://dragonflydb.io)**  
  Managed cloud service for the multi-threaded, shared-nothing Dragonfly cache engine delivering massive vertical throughput and lower memory overhead with Redis/Memcached compatibility.

- **[Hazelcast Viridian (Hazelcast Cloud)](https://hazelcast.com)**  
  Serverless and dedicated cloud-native distributed in-memory data grid engineered for sub-millisecond microservice caching and real-time stream enrichment.

- **[Momento Cache](https://gomomento.com)**  
  True serverless, zero-configuration in-memory cache service providing pay-per-request pricing, instant elastic scaling, and sub-millisecond gRPC/HTTP SDK access.

- **[Upstash](https://upstash.com)**  
  Serverless Redis/Valkey-compatible data platform built for edge and serverless functions with per-request pricing, global multi-region replication, and REST APIs.

- **[Amazon ElastiCache](https://amazon.com)**  
  Fully managed AWS in-memory caching service supporting Valkey, Redis OSS, and Memcached with Serverless auto-scaling, Multi-AZ failover, and microsecond read latency.

- **[Azure Cache for Redis & Azure Managed Redis](https://microsoft.com)**  
  Managed cloud caching service on Microsoft Azure providing dedicated enterprise Redis tiers, Active-Active geo-distribution, and private VNet integration.

- **[Aerospike Cloud](https://aerospike.com)**  
  Managed real-time database and caching platform utilizing a Hybrid Memory Architecture (RAM indexes + NVMe flash) for predictable sub-millisecond latency at massive scale.

- **[Google Cloud Memorystore](https://google.com)**  
  Fully managed Valkey, Redis, and Memcached service on Google Cloud offering automated replication, zero-downtime scaling, and high-throughput low-latency caching.

## Open-Source GitHub Projects

- **[Valkey (`valkey-io/valkey`)](https://github.com)**  
  BSD-3-Clause Linux Foundation open-source high-performance key-value cache and data-structure store forked from Redis featuring multi-threaded I/O, clustering, and Lua/Wasm scripting.

- **[Dragonfly (`dragonflydb/dragonfly`)](https://github.com)**  
  BSL-1.1 modern multi-threaded, shared-nothing in-memory cache written in C++ drop-in compatible with Redis and Memcached APIs offering up to 25x higher throughput and 30% lower RAM usage.

- **[Garnet (`microsoft/garnet`)](https://github.com)**  
  MIT-licensed high-performance remote cache-store from Microsoft Research built on Tsavorite supporting Redis RESP protocol, multi-threaded lock-free execution, and tiered RAM/SSD storage.

- **[Memcached (`memcached/memcached`)](https://github.com)**  
  BSD-3-Clause industry-standard distributed memory object caching system engineered for extreme simplicity, multi-threaded slab allocation, and horizontal web-tier caching.

- **[KeyDB (`Snapchat/KeyDB`)](https://github.com)**  
  BSD-3-Clause multithreaded fork of Redis maintained by Snap Inc. featuring Active-Active multi-master replication, FLASH storage tiering, and sub-millisecond latency.

- **[Caffeine (`ben-manes/caffeine`)](https://github.com)**  
  Apache-2.0 high-performance, near-optimal in-process caching library for Java/JVM implementing W-TinyLFU eviction, asynchronous loading, and refresh-ahead policies.

- **[Moka (`moka-rs/moka`)](https://github.com)**  
  MIT / Apache-2.0 fast, concurrent in-process memory cache library for Rust inspired by Caffeine featuring TinyLFU admission/eviction, time-to-live (TTL), and time-to-idle (TTI) expiration.

- **[Ristretto (`dgraph-io/ristretto`)](https://github.com)**  
  Apache-2.0 high-performance, contention-free memory-bound Go cache library utilizing Sampled LFU admission and TinyLFU eviction for maximum hit ratios.

- **[BigCache (`allegro/bigcache`) & FreeCache (`coocood/freecache`)](https://github.com)**  
  Apache-2.0 / MIT zero-GC-overhead in-process Go caching libraries engineered to store millions of objects in RAM without triggering Go garbage-collection pauses.

- **[groupcache (`golang/groupcache`)](https://github.com)**  
  Apache-2.0 distributed caching and cache-filling library written in Go with built-in singleflight thundering-herd protection and peer-to-peer HTTP/protobuf sharding.

- **[Hazelcast Platform (`hazelcast/hazelcast`)](https://github.com)**  
  Apache-2.0 distributed in-memory data grid (IMDG) providing partitioned maps, near-cache invalidation, distributed locks, and compute-over-cache APIs.

- **[Apache Ignite (`apache/ignite-3`)](https://github.com)**  
  Apache-2.0 distributed memory-centric database and caching platform offering ACID SQL transactions, colocated compute, and persistent memory tiers.

- **[Varnish Cache (`varnishcache/varnish-cache`)](https://github.com)**  
  BSD-2-Clause ultra-fast HTTP reverse-proxy accelerator storing rendered web pages and API responses in virtual memory using programmable VCL (Varnish Configuration Language).

- **[Apache Kvrocks (`apache/kvrocks`)](https://github.com)**  
  Apache-2.0 distributed key-value datastore compatible with the Redis protocol using RocksDB to cache datasets larger than physical RAM while maintaining low latency.

- **[Twemproxy / nutcracker (`twitter/twemproxy`) & Envoy Redis Proxy (`envoyproxy/envoy`)](https://github.com)**  
  Apache-2.0 lightweight caching proxies providing connection pooling, consistent-hashing sharding, and automatic failover across pools of Memcached and Valkey/Redis nodes.

- **[cachetools (`tkem/cachetools`) & aiocache (`aio-libs/aiocache`)](https://github.com)**  
  MIT / BSD-3-Clause extensible Python in-memory caching libraries providing `@cached` decorators, LRU/LFU/TTL algorithms, and unified async backends for Valkey/Redis and Memcached.

- **[FusionCache (`ZiggyCreatures/FusionCache`)](https://github.com)**  
  MIT-licensed easy-to-use, high-performance hybrid cache for .NET uniting local L1 memory caching with distributed L2 Redis/Valkey backplanes, fail-safe fallbacks, and stampede protection.

### Additional Strong Open-Source Options

- **[Redka (`nalgeon/redka`)](https://github.com)** for a BSD-3-Clause lightweight Redis-compatible in-memory and disk-backed cache built in Go on top of SQLite.
- **[Cache2k (`cache2k/cache2k`)](https://github.com)** for an Apache-2.0 ultra-low-latency in-process Java caching library featuring lock-free non-blocking reads and smart eviction.
- **[node-cache / lru-cache (`isaacs/node-lru-cache`)](https://github.com)** for an ISC-licensed high-speed in-memory LRU/TTL cache library for Node.js and TypeScript backends.
- **[Souin (`darkweak/souin`)](https://github.com)** for an MIT-licensed RFC-compliant HTTP cache middleware supporting Caddy, Traefik, NGINX, and Envoy backed by Badger, Otter, or Valkey.
- **[Otter (`maypok86/otter`)](https://github.com)** for an Apache-2.0 lock-free, S3-FIFO/W-TinyLFU high-performance in-memory cache library for Go applications.
