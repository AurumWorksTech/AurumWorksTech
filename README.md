# Cameron Tapp · AurumWorksTech

IT and security operations for K-12 schools. I build and publish practical tools I use day to day — Active Directory health checks, Meraki Wi-Fi diagnostics, DNS migration helpers and LANCache deployments — so other IT teams can pick them up without starting from scratch.

## Tools

### Wi-Fi & networking

- **[meraki-wifi-health](https://github.com/AurumWorksTech/meraki-wifi-health)** — Read-only Cisco Meraki Wi-Fi health audits (Python standard library only). Scores a network or whole organization, produces an AP troubleshooting matrix with per-band p90 utilization, over-the-air packet loss, latency and client experience on one line, and includes a `dhcp` connection-failure drilldown that flags blocked clients. `v0.5.1`
- **[DNS-Migration-Toolkit](https://github.com/AurumWorksTech/DNS-Migration-Toolkit)** — Provider-independent public DNS snapshots and before/after comparisons using Bash and `dig`. No provider API, no Python/jq, CI-friendly exit codes, refuses to write snapshots on query failures.

### Caching (LANCache)

- **[lancache-cockpit](https://github.com/AurumWorksTech/lancache-cockpit)** — LANCache for Rocky Linux 10 / AlmaLinux 10 built on Podman + Quadlet, BIND9 and Nginx, with a native Cockpit dashboard for cache HIT rate, estimated bandwidth saved, origin traffic and historical charts. Optional nightly host updates with a guarded reboot timer. `v0.4.0 release candidate`
- **[lancache-docker-bind9](https://github.com/AurumWorksTech/lancache-docker-bind9)** — Docker Compose version: Nginx HTTP cache, BIND9 interception for Microsoft/Google/Adobe, and Netdata monitoring.
- **[nginx_lancache](https://github.com/AurumWorksTech/nginx_lancache)** — Nginx caching config and BIND9 zones for Microsoft, Google and Adobe HTTP downloads (Debian-tuned). Used as the upstream config source by the two LANCache projects above.

### Windows / Active Directory

- **[ADHealth](https://github.com/AurumWorksTech/ADHealth)** — Portable Windows PowerShell 5.1 Active Directory health audit: replication, DNS (A records, DSA GUID CNAMEs, LDAP SRV), SYSVOL/NETLOGON, DC services/events and dcdiag, with guarded, confirmation-required repair modes for specific DNS/replication issues. `2.4.0-preview — validate in a lab before repairs`

## Approach

- **Audit first, read-only by default.** Tools should show you what is wrong before changing anything; any repair is explicit, targeted and gated.
- **Low dependencies.** Standard-library Python, single-file PowerShell, and Bash + standard utilities where possible.
- **Honest about limits.** Each README lists requirements, quick start, how to read the results and known limitations.

## Notes

Licenses vary by repository (MIT or GPL-3.0) — check the LICENSE file in each project. Issues and sanitized bug reports are welcome on the relevant repository.
