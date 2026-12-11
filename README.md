I design and build distributed systems in Go, from message brokers and pipelines to the Kubernetes fleets they run on. Austin, Texas · [ashtonkinslow.com](https://www.ashtonkinslow.com)

## Go libraries

- [mqttv5](https://github.com/ashtonian/mqttv5): MQTT v5 client with reconnects, session resumption and in-flight replay built in. Fails over across brokers, fans out to independent ones, and keeps publishing through outages and restarts. Standard library only at its core.
- [pkg/quarry](https://github.com/ashtonian/pkg/tree/main/quarry): Resource APIs from Go struct tags: filters, sorts, keyset pages, search, facets and patches, served as one HTTP contract. Runs on PostgreSQL, SQLite, CockroachDB or in memory, with Go and TypeScript clients.
- [pkg/config](https://github.com/ashtonian/pkg/tree/main/config): Typed configuration from defaults, files, environment and flags. Validated, hot-reloadable and redacted when printed. Built on koanf, with a Kong provider for CLI flags.
- [pkg/httpx](https://github.com/ashtonian/pkg/tree/main/httpx): Retries, circuit breakers, ETag caching, compression and rate limits for a plain `http.Client`, as composable `RoundTripper` layers.
- [pkg/gowalker](https://github.com/ashtonian/pkg/tree/main/gowalker): Struct-tag plumbing for libraries configured by tags: field naming conventions, per-type metadata, field readers and writers.

Each is an independently versioned module in [pkg](https://github.com/ashtonian/pkg), alongside `state`, `process`, `onepassword` and `jsonvalue`.

## Tools and infrastructure

- [argo-fleet](https://github.com/ashtonian/argo-fleet): Argo CD ApplicationSet patterns for running one Git repo across a Kubernetes fleet, compared at one cluster, hundreds and 10,000. One approach renders through [charmap](https://github.com/ashtonian/charmap), which replaces `<::KEY::>` tokens with explicitly named values, all or nothing.
- [vernemq-stress-test](https://github.com/ashtonian/vernemq-stress-test): Benchmark and chaos suite for VerneMQ clusters. Eleven scenarios, from node failure to network partitions and rolling upgrades, on AWS or locally in Docker, A/B against any git ref.

## Earlier

- [RQL.NET](https://github.com/ashtonian/RQL.NET): Resource query language for .NET web apps. Builds dynamic SQL queries from user-submitted JSON.
