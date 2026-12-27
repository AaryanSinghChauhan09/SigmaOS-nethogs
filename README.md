# SigmaOS-nethogs

Per-process and per-interface network bandwidth monitor for SigmaOS.

Live per-process view delegates to `nethogs(1)` (sudo). Interface-level
rates — `ifaces`, `bw`, `top` — are computed daemon-free from
`/proc/net/dev` counter deltas: no nethogs, no sudo, no root.

## Commands

```
sigmaos-nethogs iface [IFACE]      Live per-process bandwidth (nethogs, sudo)
sigmaos-nethogs trace IFACE [SEC]  nethogs snapshot for SEC seconds (default 5)
sigmaos-nethogs ifaces [SEC]       Interfaces with RX/TX rates (default 2s)
sigmaos-nethogs bw IFACE [SEC]     RX/TX bandwidth for IFACE (default 2s)
sigmaos-nethogs top [SEC]          Top interfaces by bandwidth (default 2s)
sigmaos-nethogs -h|--help          Show this help
```

`ifaces`/`bw`/`top` need no privileges. `iface`/`trace` need nethogs
installed and sudo for packet capture.

- **Kind:** system_tool
- **Language:** Shell
- **Provides:** `bandwidth-monitor`

## Test evidence

`bash -n` clean; live-verified `bw`/`ifaces`/`top` on real `/proc/net/dev`.

## See Also

`SigmaOS-ethtool`, `SigmaOS-tcpdump`, `SigmaOS-vmstat`, `SigmaOS-iftop`.
