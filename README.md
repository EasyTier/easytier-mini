# easytier-mini releases

This repository builds and publishes the compact
[`easytier-mini`](https://github.com/EasyTier/EasyTier/tree/main/easytier-contrib/easytier-mini)
client from the main EasyTier repository. The source code remains in
[`EasyTier/EasyTier`](https://github.com/EasyTier/EasyTier); this repository
contains release automation only.

## Quick downloads

The current build is the
[`v2.7.2`](https://github.com/EasyTier/easytier-mini/releases/tag/v2.7.2)
release. Its base is the
[EasyTier v2.7.2 source tag](https://github.com/EasyTier/EasyTier/tree/v2.7.2).
The release notes link to the exact commit used for the build.
Choose your platform below to download it directly.

| System | Architecture | Download |
| --- | --- | --- |
| Linux | x86-64 | [Download](https://github.com/EasyTier/easytier-mini/releases/download/v2.7.2/easytier-mini-linux-x86_64-v2.7.2.zip) |
| Linux | AArch64 | [Download](https://github.com/EasyTier/easytier-mini/releases/download/v2.7.2/easytier-mini-linux-aarch64-v2.7.2.zip) |
| Linux | RISC-V 64 | [Download](https://github.com/EasyTier/easytier-mini/releases/download/v2.7.2/easytier-mini-linux-riscv64-v2.7.2.zip) |
| Linux | LoongArch64 | [Download](https://github.com/EasyTier/easytier-mini/releases/download/v2.7.2/easytier-mini-linux-loongarch64-v2.7.2.zip) |
| Linux | ARMv7 hard float | [Download](https://github.com/EasyTier/easytier-mini/releases/download/v2.7.2/easytier-mini-linux-armv7hf-v2.7.2.zip) |
| Linux | ARMv7 soft float | [Download](https://github.com/EasyTier/easytier-mini/releases/download/v2.7.2/easytier-mini-linux-armv7-v2.7.2.zip) |
| Linux | ARM hard float | [Download](https://github.com/EasyTier/easytier-mini/releases/download/v2.7.2/easytier-mini-linux-armhf-v2.7.2.zip) |
| Linux | ARM soft float | [Download](https://github.com/EasyTier/easytier-mini/releases/download/v2.7.2/easytier-mini-linux-arm-v2.7.2.zip) |
| Linux | MIPS | [Download](https://github.com/EasyTier/easytier-mini/releases/download/v2.7.2/easytier-mini-linux-mips-v2.7.2.zip) |
| Linux | MIPSEL | [Download](https://github.com/EasyTier/easytier-mini/releases/download/v2.7.2/easytier-mini-linux-mipsel-v2.7.2.zip) |
| FreeBSD 14+ | x86-64 | [Download](https://github.com/EasyTier/easytier-mini/releases/download/v2.7.2/easytier-mini-freebsd-14-x86_64-v2.7.2.zip) |
| macOS | x86-64 | [Download](https://github.com/EasyTier/easytier-mini/releases/download/v2.7.2/easytier-mini-macos-x86_64-v2.7.2.zip) |
| macOS | Apple Silicon | [Download](https://github.com/EasyTier/easytier-mini/releases/download/v2.7.2/easytier-mini-macos-aarch64-v2.7.2.zip) |
| Windows | x86-64 | [Download](https://github.com/EasyTier/easytier-mini/releases/download/v2.7.2/easytier-mini-windows-x86_64-v2.7.2.zip) |
| Windows | x86 | [Download](https://github.com/EasyTier/easytier-mini/releases/download/v2.7.2/easytier-mini-windows-i686-v2.7.2.zip) |
| Windows | ARM64 | [Download](https://github.com/EasyTier/easytier-mini/releases/download/v2.7.2/easytier-mini-windows-arm64-v2.7.2.zip) |

[Browse all releases](https://github.com/EasyTier/easytier-mini/releases) or
[download `SHA256SUMS`](https://github.com/EasyTier/easytier-mini/releases/download/v2.7.2/SHA256SUMS)
to verify an archive.

## Release contents

Each release provides one ZIP archive for each of the 16 non-GUI EasyTier
Core targets.

- Linux: x86-64, AArch64, RISC-V 64, LoongArch64, ARMv7 hard/soft float,
  ARM hard/soft float, MIPS, and MIPSEL
- FreeBSD 14+ x86-64
- macOS x86-64 and Apple Silicon
- Windows x86-64, x86, and ARM64

Windows archives also contain the matching `wintun.dll`. Every release links
to the exact EasyTier source commit and includes SHA-256 checksums.

## What mini supports

`easytier-mini` can join an EasyTier network, accept incoming connections and
relay traffic. Start it with a local TOML file or an EasyTier Web config
server. You can also combine `-c` and `-w` in one command.

```sh
easytier-mini -c mini.toml
easytier-mini -w udp://config-server.example.org:22020/TOKEN
```

Use TOML or EasyTier Web for network settings. Mini has no `--network-name`,
`--network-secret`, `--peers`, `--listeners`, `--ipv4`, `--dhcp` or
`--proxy-networks` options. See the [example TOML][mini-source] for a node
that both listens and connects to a peer.

| Networking | Support | Configuration and limits |
| --- | --- | --- |
| Peer connections | Supported | Set `network_name` and `network_secret` under `[network_identity]`. Use `[[peer]]` for outgoing connections and `listeners` for incoming connections. |
| Tunnels | Partial | Only `tcp://` and `udp://` work for peers, listeners and `mapped_listeners`. No WebSocket (WS/WSS), WireGuard, QUIC or FakeTCP tunnels. |
| NAT traversal | Partial | STUN and UDP hole punching work. TCP hole punching and UPnP are disabled. |
| Endpoint discovery and DERP | Unsupported | Mini skips `http://`, `https://`, `txt://` and `srv://` peer URLs and cannot connect over DERP. |
| Virtual addresses | Partial | Set `ipv4` or use `dhcp = true`. Static `ipv6` works. No DHCPv6, public IPv6 provider or automatic public IPv6 allocation. |
| Virtual interface | Supported | Use the OS TUN device or set `no_tun = true` under `[flags]` to use smoltcp without TUN. TUN settings include `dev_name` and `mtu`. |
| Routing and access control | Supported | OSPF routing, manual IPv4 `routes`, ACLs and TCP/UDP allowlists. Select exit nodes with `exit_nodes` or serve as one with `enable_exit_node = true` under `[flags]`. |
| Subnet proxy | Supported | Advertise IPv4 subnets with `[[proxy_network]]` and proxy TCP, UDP and ICMP traffic. |
| Encryption | Partial | AES-GCM is the default. If you select ChaCha20, mini falls back to AES-GCM. |
| UDP forward error correction (FEC) | Supported | Both peers must support FEC. Either can request it with `enable_udp_fec = true` under `[flags]`. |
| Acceleration and compression | Unsupported | No KCP or QUIC proxying, Zstd or LZO compression. |
| Extra services | Unsupported | No Magic DNS, SOCKS5 proxy, VPN portal, port forwarding or UDP broadcast relay. |

**Check the running node when reusing a full EasyTier configuration.**
Mini can preserve settings that it skips at runtime. For example, EasyTier
Web can still show a port forwarding rule even though mini never opens the
port. Other settings, such as `dhcpv6 = true`, prevent the instance from
starting.

### Configuration and management

| Feature | Support | Options and limits |
| --- | --- | --- |
| Local configuration | Partial | `-c` / `--config` reads one static TOML file. No configuration directory, stdin input or `${VAR}` expansion. |
| EasyTier Web client | Supported | `-w` / `--config-server` requires a full TCP or UDP URL with a token. `--machine-id`, `--hostname` and `--secure-mode` apply to the Web client. |
| Multiple networks | Partial | Web can create, update and remove multiple instances alongside the static local one. Mini supports heartbeats and live configuration patches. |
| Local RPC | Partial | Read-only queries on `127.0.0.1:15888`. No `--rpc-portal` override, configuration writes or logger control. The port must be free. |
| Process management | Partial | Mini runs in the foreground and logs to the console. Use a service manager for background operation. No `--daemon`, file logging or management event journal. |

Mini provides `-h` / `--help` and `-V` / `--version`. To inspect a running
node, install `easytier-cli` separately. Mini has no built-in subcommands.
The following queries use its local RPC port.

```sh
easytier-cli node info
easytier-cli peer
easytier-cli route
easytier-cli connector list
```

With multiple instances, select one by ID or unique name, for example
`easytier-cli --instance-name office node info`. The `node config` command
returns no configuration text on mini.

## How the release binaries are built

The [release workflow](.github/workflows/release.yml) builds the
[`easytier-mini` crate][mini-source] with Rust 1.95 and the size-optimized
`mini` profile. Linux binaries use static musl linking.

| Targets | Builder |
| --- | --- |
| Linux AArch64, macOS and Windows | Cargo |
| Linux RISC-V 64, LoongArch64 and 32-bit ARM, plus FreeBSD | `cargo zigbuild` |
| Linux x86-64 | `build-x86_64.sh` uses Cargo, Clang and LLD to produce a static PIE. |
| Linux MIPS and MIPSEL | `build-mips.sh` uses musl-cross toolchains, Rust's bundled LLD, static addressing and immediate abort on panic. |

Both scripts rebuild `std` from `rust-src` for size and use LLD to fold
identical code. The x86-64 script also rebuilds `panic_abort`. The workflow
checks the **uncompressed executable** size before packaging. It must be
under 5,000,000 bytes on Linux x86-64 and under 5,500,000 bytes on each
Linux MIPS target.

[mini-source]: https://github.com/EasyTier/EasyTier/tree/12e4fd7d34a5d0c6c2ba15efcc0672fc576f044c/easytier-contrib/easytier-mini

## Publishing a release

Run the **Release easytier-mini** workflow and provide:

- `source_ref`: an EasyTier tag, branch, or commit
- `release_tag`: the tag to create in this repository
- `prerelease`: whether the release is a development preview

For a stable release, set both refs to the corresponding EasyTier tag.
If a build fix landed after the tag, set `source_ref` to the full 40-character
commit SHA on EasyTier's `main` branch. That commit must include the tag in
its history. In both cases, `release_tag` must match the version declared by
the `easytier-mini` crate.

After publishing a stable release, the workflow updates Quick downloads on
`main`. Prereleases may build an explicitly recorded development commit
and leave Quick downloads unchanged.
