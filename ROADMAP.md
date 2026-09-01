# vaultHealth Roadmap

HashiCorp Vault health plugin. Feature parity with monokit1 `vaultHealth/`.

## Scaffolding

- [X] Plugin skeleton from pluginTemplate (go.mod, justfile, Containerfile, test harness)
- [X] Example config `config/vault.yml`
- [ ] Config struct + `vault.yml` case wired into monokit_lib
- [ ] Containerfile: vault test fixture
- [ ] Podman integration tests

## Features

- [ ] Vault installation detection + systemd service alarm (detection also gates the
      plugin, so deleting the config disables it)
- [ ] API reachability alarm (TLS: verify, ca-cert, cert/key files; max response time limit)
- [ ] Initialization status check (initialized vs uninitialized reported separately from sealed)
- [ ] Seal status check (sealed-vault alarm)
- [ ] Cluster leader check (no-leader / leader-available alarms)
- [ ] Raft cluster state + configuration checks (cluster-leadership alarm)
- [ ] Cluster node health + network partition detection
- [ ] Quorum validation
- [ ] Cluster/raft performance checks (optional)
- [ ] Replication status check
- [ ] Prometheus sys/metrics scrape (optional, needs policy)
- [ ] Version update check against latest release (version-update alarm)
  - [ ] Semver comparison for "is the released version newer" — wants the exported
        comparison helper from lib rather than a plugin-local copy
- [ ] Node role reporting (standalone / leader / follower from the raft mode)
- [ ] Vault version reporting (monokit2: osHealth vlib `vault.go`)
- [ ] Health summary box output, compact and full (depends on the lib renderer)
- [ ] Health data POST to the server API (depends on base client/server API)
