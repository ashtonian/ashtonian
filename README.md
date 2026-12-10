I design and build distributed systems in Go, from message brokers and pipelines to the Kubernetes fleets they run on. Austin, Texas · [ashtonkinslow.com](https://www.ashtonkinslow.com)

## Go libraries

- [mqttv5](https://github.com/ashtonian/mqttv5): MQTT v5 client with reconnects, session resumption and in-flight replay built in. Fails over across brokers, fans out to independent ones, and keeps publishing through outages and restarts. Standard library only at its core.
- [pkg/quarry](https://github.com/ashtonian/pkg/tree/main/quarry): Resource APIs from Go struct tags: filters, sorts, keyset pages, search, facets and patches, served as one HTTP contract. Runs on PostgreSQL, SQLite, CockroachDB or in memory, with Go and TypeScript clients.
- [pkg/config](https://github.com/ashtonian/pkg/tree/main/config): Typed configuration from defaults, files, environment and flags. Validated, hot-reloadable and redacted when printed. Built on koanf, with a Kong provider for CLI flags.
- [pkg/httpx](https://github.com/ashtonian/pkg/tree/main/httpx): Retries, circuit breakers, ETag caching, compression and rate limits for a plain `http.Client`, as composable `RoundTripper` layers.
- [pkg/gowalker](https://github.com/ashtonian/pkg/tree/main/gowalker): Struct-tag plumbing for libraries configured by tags: field naming conventions, per-type metadata, field readers and writers.

Each is an independently versioned module in [pkg](https://github.com/ashtonian/pkg), alongside `state`, `process`, `onepassword` and `jsonvalue`.

## Tools and infrastructure

- [gitstead](https://github.com/ashtonian/gitstead): Find, clone and sync repos across GitHub, GitLab and Gitea/Forgejo with the right account for each. Runs coding agents in separate workspaces and backs up their uncommitted work. `brew install --cask ashtonian/tap/gitstead`
- [technitium-configurator](https://github.com/ashtonian/technitium-configurator): Configure Technitium DNS Server from YAML (settings, zones, records, apps, users and clusters), applied idempotently, or export a running server's configuration. Runs from a shell, CI, Docker or a Kubernetes Job.
- [argo-fleet](https://github.com/ashtonian/argo-fleet): Argo CD ApplicationSet patterns for running one Git repo across a Kubernetes fleet, compared at one cluster, hundreds and 10,000.
- [charmap](https://github.com/ashtonian/charmap): Replaces `<::KEY::>` tokens in manifests with explicitly named values, all or nothing. Built for GitOps render paths such as Argo CD plugins.
- [vernemq-stress-test](https://github.com/ashtonian/vernemq-stress-test): Benchmark and chaos suite for VerneMQ clusters. Eleven scenarios, from node failure to network partitions and rolling upgrades, on AWS or locally in Docker, A/B against any git ref.
- [go-ci-actions](https://github.com/ashtonian/go-ci-actions): GitHub Action that installs Go and reuses fresh module and build caches across ephemeral runners, including Go workspaces and matrix workloads.
- [ci](https://github.com/ashtonian/ci): Release and documentation checks for Go repositories. `doccheck` holds Markdown to the code it documents, `modarchive` builds each module the way a fresh consumer would, and `gitx` catches leftover merge markers.
- [dotfiles](https://github.com/ashtonian/dotfiles): macOS configuration: modular Zsh, per-machine features, Homebrew tooling, signed Git sync and app backups.

## Open source

- [VerneMQ](https://github.com/vernemq/vernemq): merged fixes for cluster readiness checks, socket handling under rapid connect and disconnect, and webhook pool concurrency, plus port configuration in its [Docker image and Helm chart](https://github.com/vernemq/docker-vernemq). More are in review.
- Also merged into [modernc.org/sqlite](https://github.com/modernc-org/sqlite), [hackney](https://github.com/benoitc/hackney), [Telegraf](https://github.com/influxdata/telegraf), [swag](https://github.com/swaggo/swag), [gocache](https://github.com/eko/gocache) and others. The full list is at [ashtonkinslow.com/open-source](https://www.ashtonkinslow.com/open-source/).

## Earlier

- [RQL.NET](https://github.com/ashtonian/RQL.NET): Resource query language for .NET web apps. Builds dynamic SQL queries from user-submitted JSON.
