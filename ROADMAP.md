# vaultHealth Roadmap

HashiCorp Vault health plugin. Feature parity with monokit1 `vaultHealth/`.

## Scaffolding

- [X] Plugin skeleton from pluginTemplate (go.mod, justfile, Containerfile, test harness)
- [X] Example config `config/vault.yml`
- [ ] Config struct + `vault.yml` case wired into monokit_lib
- [ ] Containerfile: vault test fixture
- [ ] Podman integration tests

## Features

- [ ] Vault installation detection + systemd service alarm
- [ ] API reachability alarm (TLS: verify, ca-cert, cert/key files; max response time limit)
- [ ] Seal status check (sealed-vault alarm)
- [ ] Cluster leader check (no-leader / leader-available alarms)
- [ ] Raft cluster state + configuration checks (cluster-leadership alarm)
- [ ] Cluster node health + network partition detection
- [ ] Quorum validation
- [ ] Cluster/raft performance checks (optional)
- [ ] Replication status check
- [ ] Prometheus sys/metrics scrape (optional, needs policy)
- [ ] Version update check against latest release (version-update alarm)
- [ ] Vault version reporting (monokit2: osHealth vlib `vault.go`)
