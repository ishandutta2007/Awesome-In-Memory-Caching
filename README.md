![Awesome In-Memory Caching Banner](assets/banner.svg)

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# ⚡ Awesome-In-Memory-Caching

## 🧠 Top In-Memory Caching Ecosystem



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



## 📊 Sector Overview & Market Dynamics

The global in-memory database and caching market is estimated at **$8.0B–$10.9B** in 2026 (with the broader in-memory computing and data grid market reaching **$16.8B–$28.2B**), growing at a **13%–15% CAGR** driven by real-time AI inference, vector search, and sub-millisecond application workloads. The sector exhibits **medium-to-high concentration** at the enterprise and hyperscaler summit—where AWS, Microsoft, Google, and Oracle dominate managed cloud deployments—paired with **active fragmentation** at the caching and open-source layer, where Redis licensing changes have accelerated adoption of community-led and specialized alternatives like Valkey, Dragonfly, Momento, and Upstash.

## ☁️ SaaS/Hosted Platforms

| Product | Description | Starting Price | Free Tier / Trial Limit | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[Azure Cache for Redis & Azure Managed Redis](https://microsoft.com)** | Managed cloud caching service on Microsoft Azure providing dedicated enterprise Redis tiers, Active-Active geo-distribution, and private VNet integration. | ~$0.016/hr (~$10–$40/mo depending on tier & HA) | 30-day free trial with $200 Azure credit (no permanent free tier) | ~$100B+ annual Azure & cloud services revenue |
| **[Amazon ElastiCache](https://amazon.com)** | Fully managed AWS in-memory caching service supporting Valkey, Redis OSS, and Memcached with Serverless auto-scaling, Multi-AZ failover, and microsecond read latency. | $0.0128/hr (~$9.34/mo for `cache.t4g.micro` Valkey node) | 750 hrs/mo `cache.t3.micro` for 12 months (legacy accounts) or $100 promotional credits (new accounts) | ~$100B+ annual AWS cloud revenue |
| **[Google Cloud Memorystore](https://google.com)** | Fully managed Valkey, Redis, and Memcached service on Google Cloud offering automated replication, zero-downtime scaling, and high-throughput low-latency caching. | ~$0.016/hr (~$12–$49/mo depending on tier & capacity) | 90-day free trial with $300 Google Cloud credits (no permanent free tier) | ~$40B+ annual Google Cloud revenue |
| **[Oracle Cache (OCI Cache & Oracle Coherence)](https://oracle.com)** | Fully managed in-memory caching service built on Valkey/Redis alongside Oracle Coherence distributed data grid for low-latency session, query, and microservice caching. | Metered per Redis memory GB/hr (Low Memory <=10 GB vs. High Memory >10 GB) | 30-day free trial with $300 OCI cloud credits (not in Always Free tier) | ~$40B+ annual cloud revenue ($10B+ quarterly OCI) |
| **[Redis Cloud (Redis Enterprise)](https://redis.io)** | Managed cloud in-memory caching and data platform offering Active-Active geo-replication, sub-millisecond SLA latency, auto-tiering to flash, and JSON/Vector/Search modules. | $5/mo (Essentials, 250 MB); $200/mo min (Pro) | Free forever: 30 MB storage, 30 concurrent connections, 100 ops/sec, 5 GB/mo bandwidth | ~$2B valuation; $300M+ ARR |
| **[Aerospike Cloud](https://aerospike.com)** | Managed real-time database and caching platform utilizing a Hybrid Memory Architecture (RAM indexes + NVMe flash) for predictable sub-millisecond latency at massive scale. | Custom enterprise/cloud quotes (Community Edition free self-hosted up to 8 nodes / 2.5 TB) | 60-day free multi-node trial (plus startup credits program) | ~$500M–$1B est. valuation; ~$45M–$60M est. ARR |
| **[Momento Cache](https://gomomento.com)** | True serverless, zero-configuration in-memory cache service providing pay-per-request pricing, instant elastic scaling, and sub-millisecond gRPC/HTTP SDK access. | $0.0105/hr (micro cluster) or $0.018/GiB-hr (Flex); Serverless pay-per-use | Free forever: 50 GB/mo complimentary data/traffic allowance | ~$150M est. valuation ($30M total funding) |
| **[Hazelcast Viridian (Hazelcast Cloud)](https://hazelcast.com)** | Serverless and dedicated cloud-native distributed in-memory data grid engineered for sub-millisecond microservice caching and real-time stream enrichment. | Pay-as-you-go Cloud Standard (usage-based cluster pricing) | 14-day free trial (single dev cluster, 0.5 GiB storage, single-member) | ~$10M–$32M est. annual revenue ($64M–$67M total funding) |
| **[Dragonfly Cloud](https://dragonflydb.io)** | Managed cloud service for the multi-threaded, shared-nothing Dragonfly cache engine delivering massive vertical throughput and lower memory overhead with Redis/Memcached compatibility. | $36/mo (Flex tier); $2,000/mo (Business/Enterprise) | $25 in free trial credits (no permanent free tier); 3-month free trial for BYOC | $21M total funding (Seed + Series A) |
| **[Upstash](https://upstash.com)** | Serverless Redis/Valkey-compatible data platform built for edge and serverless functions with per-request pricing, global multi-region replication, and REST APIs. | $0.20 per 100K commands (Pay-As-You-Go) or $10/mo (Fixed 250 MB) | Free forever: 500,000 commands/mo, 256 MB storage, 10 GB bandwidth | $11.9M total funding (Seed + Series A) |



## 🛠️ Open-Source GitHub Projects

- **[Redis (`redis/redis`)](https://github.com/redis/redis)** [![GitHub stars](https://img.shields.io/github/stars/redis/redis?style=social&color=white)](https://github.com/redis/redis/stargazers)  
  In-memory data structure store used as a distributed, in-memory key-value database, cache, and message broker with optional durability.

- **[Dragonfly (`dragonflydb/dragonfly`)](https://github.com/dragonflydb/dragonfly)** [![GitHub stars](https://img.shields.io/github/stars/dragonflydb/dragonfly?style=social&color=white)](https://github.com/dragonflydb/dragonfly/stargazers)  
  BSL-1.1 modern multi-threaded, shared-nothing in-memory cache written in C++ drop-in compatible with Redis and Memcached APIs offering up to 25x higher throughput and 30% lower RAM usage.

- **[Envoy Proxy (`envoyproxy/envoy`)](https://github.com/envoyproxy/envoy)** [![GitHub stars](https://img.shields.io/github/stars/envoyproxy/envoy?style=social&color=white)](https://github.com/envoyproxy/envoy/stargazers)  
  Apache-2.0 cloud-native high-performance edge and service proxy featuring built-in Redis/Valkey proxying, connection pooling, and consistent-hashing sharding.

- **[Valkey (`valkey-io/valkey`)](https://github.com/valkey-io/valkey)** [![GitHub stars](https://img.shields.io/github/stars/valkey-io/valkey?style=social&color=white)](https://github.com/valkey-io/valkey/stargazers)  
  BSD-3-Clause Linux Foundation open-source high-performance key-value cache and data-structure store forked from Redis featuring multi-threaded I/O, clustering, and Lua/Wasm scripting.

- **[Caffeine (`ben-manes/caffeine`)](https://github.com/ben-manes/caffeine)** [![GitHub stars](https://img.shields.io/github/stars/ben-manes/caffeine?style=social&color=white)](https://github.com/ben-manes/caffeine/stargazers)  
  Apache-2.0 high-performance, near-optimal in-process caching library for Java/JVM implementing W-TinyLFU eviction, asynchronous loading, and refresh-ahead policies.

- **[Memcached (`memcached/memcached`)](https://github.com/memcached/memcached)** [![GitHub stars](https://img.shields.io/github/stars/memcached/memcached?style=social&color=white)](https://github.com/memcached/memcached/stargazers)  
  BSD-3-Clause industry-standard distributed memory object caching system engineered for extreme simplicity, multi-threaded slab allocation, and horizontal web-tier caching.

- **[groupcache (`golang/groupcache`)](https://github.com/golang/groupcache)** [![GitHub stars](https://img.shields.io/github/stars/golang/groupcache?style=social&color=white)](https://github.com/golang/groupcache/stargazers)  
  Apache-2.0 distributed caching and cache-filling library written in Go with built-in singleflight thundering-herd protection and peer-to-peer HTTP/protobuf sharding.

- **[KeyDB (`Snapchat/KeyDB`)](https://github.com/Snapchat/KeyDB)** [![GitHub stars](https://img.shields.io/github/stars/Snapchat/KeyDB?style=social&color=white)](https://github.com/Snapchat/KeyDB/stargazers)  
  BSD-3-Clause multithreaded fork of Redis maintained by Snap Inc. featuring Active-Active multi-master replication, FLASH storage tiering, and sub-millisecond latency.

- **[Twemproxy / nutcracker (`twitter/twemproxy`)](https://github.com/twitter/twemproxy)** [![GitHub stars](https://img.shields.io/github/stars/twitter/twemproxy?style=social&color=white)](https://github.com/twitter/twemproxy/stargazers)  
  Apache-2.0 fast, lightweight proxy for Memcached and Redis protocols reducing open connections to backend caching servers.

- **[Garnet (`microsoft/garnet`)](https://github.com/microsoft/garnet)** [![GitHub stars](https://img.shields.io/github/stars/microsoft/garnet?style=social&color=white)](https://github.com/microsoft/garnet/stargazers)  
  MIT-licensed high-performance remote cache-store from Microsoft Research built on Tsavorite supporting Redis RESP protocol, multi-threaded lock-free execution, and tiered RAM/SSD storage.

- **[BigCache (`allegro/bigcache`)](https://github.com/allegro/bigcache)** [![GitHub stars](https://img.shields.io/github/stars/allegro/bigcache?style=social&color=white)](https://github.com/allegro/bigcache/stargazers)  
  Apache-2.0 fast, concurrent, evicting in-memory cache for Go engineered to store gigabytes of entries without triggering Go garbage-collection pauses.

- **[Ristretto (`dgraph-io/ristretto`)](https://github.com/dgraph-io/ristretto)** [![GitHub stars](https://img.shields.io/github/stars/dgraph-io/ristretto?style=social&color=white)](https://github.com/dgraph-io/ristretto/stargazers)  
  Apache-2.0 high-performance, contention-free memory-bound Go cache library utilizing Sampled LFU admission and TinyLFU eviction for maximum hit ratios.

- **[Hazelcast Platform (`hazelcast/hazelcast`)](https://github.com/hazelcast/hazelcast)** [![GitHub stars](https://img.shields.io/github/stars/hazelcast/hazelcast?style=social&color=white)](https://github.com/hazelcast/hazelcast/stargazers)  
  Apache-2.0 distributed in-memory data grid (IMDG) providing partitioned maps, near-cache invalidation, distributed locks, and compute-over-cache APIs.

- **[node-lru-cache (`isaacs/node-lru-cache`)](https://github.com/isaacs/node-lru-cache)** [![GitHub stars](https://img.shields.io/github/stars/isaacs/node-lru-cache?style=social&color=white)](https://github.com/isaacs/node-lru-cache/stargazers)  
  ISC-licensed high-speed in-memory LRU/TTL cache library for Node.js and TypeScript backends.

- **[FreeCache (`coocood/freecache`)](https://github.com/coocood/freecache)** [![GitHub stars](https://img.shields.io/github/stars/coocood/freecache?style=social&color=white)](https://github.com/coocood/freecache/stargazers)  
  MIT-licensed zero-GC-overhead in-memory cache library for Go capable of storing hundreds of millions of objects in RAM.

- **[Redka (`nalgeon/redka`)](https://github.com/nalgeon/redka)** [![GitHub stars](https://img.shields.io/github/stars/nalgeon/redka?style=social&color=white)](https://github.com/nalgeon/redka/stargazers)  
  BSD-3-Clause lightweight Redis-compatible in-memory and disk-backed cache built in Go on top of SQLite.

- **[Apache Kvrocks (`apache/kvrocks`)](https://github.com/apache/kvrocks)** [![GitHub stars](https://img.shields.io/github/stars/apache/kvrocks?style=social&color=white)](https://github.com/apache/kvrocks/stargazers)  
  Apache-2.0 distributed key-value datastore compatible with the Redis protocol using RocksDB to cache datasets larger than physical RAM while maintaining low latency.

- **[Varnish Cache (`varnishcache/varnish-cache`)](https://github.com/varnishcache/varnish-cache)** [![GitHub stars](https://img.shields.io/github/stars/varnishcache/varnish-cache?style=social&color=white)](https://github.com/varnishcache/varnish-cache/stargazers)  
  BSD-2-Clause ultra-fast HTTP reverse-proxy accelerator storing rendered web pages and API responses in virtual memory using programmable VCL (Varnish Configuration Language).

- **[FusionCache (`ZiggyCreatures/FusionCache`)](https://github.com/ZiggyCreatures/FusionCache)** [![GitHub stars](https://img.shields.io/github/stars/ZiggyCreatures/FusionCache?style=social&color=white)](https://github.com/ZiggyCreatures/FusionCache/stargazers)  
  MIT-licensed easy-to-use, high-performance hybrid cache for .NET uniting local L1 memory caching with distributed L2 Redis/Valkey backplanes, fail-safe fallbacks, and stampede protection.

- **[cachetools (`tkem/cachetools`)](https://github.com/tkem/cachetools)** [![GitHub stars](https://img.shields.io/github/stars/tkem/cachetools?style=social&color=white)](https://github.com/tkem/cachetools/stargazers)  
  MIT-licensed extensible Python in-memory caching library providing `@cached` decorators and LRU/LFU/TTL/RRCache algorithms.

- **[Moka (`moka-rs/moka`)](https://github.com/moka-rs/moka)** [![GitHub stars](https://img.shields.io/github/stars/moka-rs/moka?style=social&color=white)](https://github.com/moka-rs/moka/stargazers)  
  MIT / Apache-2.0 fast, concurrent in-process memory cache library for Rust inspired by Caffeine featuring TinyLFU admission/eviction, time-to-live (TTL), and time-to-idle (TTI) expiration.

- **[Otter (`maypok86/otter`)](https://github.com/maypok86/otter)** [![GitHub stars](https://img.shields.io/github/stars/maypok86/otter?style=social&color=white)](https://github.com/maypok86/otter/stargazers)  
  Apache-2.0 lock-free, S3-FIFO/W-TinyLFU high-performance in-memory cache library for Go applications.

- **[Apache Geode (`apache/geode`)](https://github.com/apache/geode)** [![GitHub stars](https://img.shields.io/github/stars/apache/geode?style=social&color=white)](https://github.com/apache/geode/stargazers)  
  Apache-2.0 distributed in-memory data management platform providing low-latency, high-concurrency, and consistent caching across clustered nodes.

- **[Ehcache 3 (`ehcache/ehcache3`)](https://github.com/ehcache/ehcache3)** [![GitHub stars](https://img.shields.io/github/stars/ehcache/ehcache3?style=social&color=white)](https://github.com/ehcache/ehcache3/stargazers)  
  Apache-2.0 widely adopted Java JSR-107 (JCache) compliant caching library supporting tiered off-heap and disk storage.

- **[aiocache (`aio-libs/aiocache`)](https://github.com/aio-libs/aiocache)** [![GitHub stars](https://img.shields.io/github/stars/aio-libs/aiocache?style=social&color=white)](https://github.com/aio-libs/aiocache/stargazers)  
  BSD-3-Clause async Python caching library offering unified backends for in-memory, Valkey/Redis, and Memcached.

- **[Souin (`darkweak/souin`)](https://github.com/darkweak/souin)** [![GitHub stars](https://img.shields.io/github/stars/darkweak/souin?style=social&color=white)](https://github.com/darkweak/souin/stargazers)  
  MIT-licensed RFC-compliant HTTP cache middleware supporting Caddy, Traefik, NGINX, and Envoy backed by Badger, Otter, or Valkey.

- **[Cache2k (`cache2k/cache2k`)](https://github.com/cache2k/cache2k)** [![GitHub stars](https://img.shields.io/github/stars/cache2k/cache2k?style=social&color=white)](https://github.com/cache2k/cache2k/stargazers)  
  Apache-2.0 ultra-low-latency in-process Java caching library featuring lock-free non-blocking reads and smart eviction.

- **[Apache Ignite (`apache/ignite-3`)](https://github.com/apache/ignite-3)** [![GitHub stars](https://img.shields.io/github/stars/apache/ignite-3?style=social&color=white)](https://github.com/apache/ignite-3/stargazers)  
  Apache-2.0 distributed memory-centric database and caching platform offering ACID SQL transactions, colocated compute, and persistent memory tiers.

## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-In-Memory-Caching&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-In-Memory-Caching&type=date&legend=top-left)

## 💖 Support

Thank you for exploring **Awesome-In-Memory-Caching**! 🙏 If you find this curated list helpful:
- ⭐ **Star** this repository to help others discover it
- 🍴 **Fork** and contribute your favorite caching tools or updates
- 📢 **Share** it with your team and community
- ☕ **Buy me a coffee** via the [GitHub Sponsors Dashboard](https://github.com/sponsors/ishandutta2007)
