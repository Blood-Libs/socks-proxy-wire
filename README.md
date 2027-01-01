# `socks_proxy_wire` — Pure Blood HAProxy PROXY Protocol v1/v2 & SOCKS4/4a/5 Wire Codecs

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/socks-proxy-wire/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/socks-proxy-wire/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-apache2.svg" alt="Apache-2.0"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/socks-proxy-wire@v0.1.0 --name socks_proxy_wire`
> **Docs & Benchmarks:** [blood-libs.github.io/socks-proxy-wire/](https://blood-libs.github.io/socks-proxy-wire/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Web, HTTP & Wire Protocols

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.172 ms | 0.312 ms | **Blood 1.82× faster** |
| WASM32 `Oz` gz | 33.5 KiB | 13.8 KiB | +142% |
| Native ELF / RSS | 180.9 KiB / 1924 KiB | 312.8 KiB / 2200 KiB | -42% ELF |
| LLVM Tests | 28/28 passed (0.91s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Complete, sans-I/O, clean-room pure **Blood `v0.0.26`** wire codecs for **HAProxy PROXY Protocol v1 & v2** (with zero-allocation TLV iteration, SSL sub-TLVs, AWS PrivateLink VPC Endpoint ID, and Castagnoli CRC32C checksum verification) and **SOCKS4 / SOCKS4a / SOCKS5** (RFC 1928 handshake/requests/replies/UDP relay + RFC 1929 Username/Password authentication).

- **Pure & freestanding:** `caps: []`, `0 unsafe`, `0 extern service`, zero external dependencies (stdlib only), zero disk/network I/O — works identically on native LLVM, BIR VM, and freestanding `wasm32-unknown-unknown` (`0` host imports).
- **Zero-allocation parsers:** `parse_v1`, `parse_v2`, `parse_header`, `TlvIter` (`@derive(Copy)`), `verify_crc32c`, `parse_socks4_request`, `parse_socks5_request`, and `parse_socks5_udp` all operate directly over `[u8]` with **0 heap allocations** (proved by `@budget(max_heap_allocs: 0)` tests).
- **Compact `Copy` models:** `V1Header` (56 B), `V2Header` (56 B), and `ProxyHeader` (64 B) avoid 216-byte inline UNIX path copies by referencing UNIX socket slots via zero-copy slices (`unix_src_bytes` / `unix_dst_bytes`).
- **Strict wire validation:** Parity with `misalcedo/ppp` `2.3.0` and HAProxy 2.9 `proxy-protocol.txt` (leading-zero rejection in IPv4 octets and TCP ports, RFC 4291 IPv6 validation, 107-byte v1 limit, streaming `Incomplete` vs `Complete` vs terminal `Error`).

## Installation

Add `socks_proxy_wire` to your `package.blood`:

```blood
Package {
    name: "my_proxy"
    src: "."
    deps: [
        Dep { name: "socks_proxy_wire", git: "https://github.com/Blood-Libs/socks-proxy-wire", tag: "v0.1.0", caps: [] }
    ]
    caps: []
}
```

## Quick Start

### Auto-Detect HAProxy PROXY Protocol v1 or v2 + Verify CRC32C & Walk TLVs

```blood
let status: socks_proxy_wire.ParseStatus<socks_proxy_wire.ProxyHeader> =
    socks_proxy_wire.parse_header_status(buf)

match status {
    .Complete { header: .V1(v1), consumed } => {
        // v1.addresses is .Tcp4(Ipv4Pair) | .Tcp6(Ipv6Pair) | .Unknown
    },
    .Complete { header: .V2(v2), consumed } => {
        // Verify PP2_TYPE_CRC32C if present (zero allocations via std.hash.crc32c)
        let _ = v2.verify_crc32c(buf)?
        let it: socks_proxy_wire.TlvIter = v2.tlvs(buf)
        loop {
            let .Some(tlv) = it.next_typed()? else { break }
            match tlv {
                .Alpn(proto) => { /* e.g. "h2" */ },
                .Authority(sni) => { /* e.g. "api.example.com" */ },
                .Ssl(ssl) => {
                    let sub: socks_proxy_wire.TlvIter = ssl.sub_tlv_iter()
                    // Walk SSL_VERSION (0x21), SSL_CN (0x22), SSL_CIPHER (0x23), ...
                },
                .AwsVpcEndpointId(vpce) => { /* e.g. "vpce-0123456789abcdef0" */ },
                _ => {},
            }
        }
    },
    .Incomplete { needed } => { /* read more bytes and retry */ },
    .Error(err) => { /* close connection */ },
}
```

### Build a PROXY Protocol v2 Header with Automatic CRC32C

```blood
let sub: socks_proxy_wire.SslSubTlvBuilder = socks_proxy_wire.SslSubTlvBuilder.new()
sub.push_version("TLSv1.3")?
sub.push_cipher("TLS_AES_256_GCM_SHA384")?

let b: socks_proxy_wire.V2Builder = socks_proxy_wire.V2Builder.for_ipv4(
    .Proxy,
    .Stream,
    socks_proxy_wire.Ipv4Pair.new(
        socks_proxy_wire.Ipv4Addr.new(203u8, 0u8, 113u8, 10u8),
        socks_proxy_wire.Ipv4Addr.new(10u8, 0u8, 0u8, 5u8),
        52100u16,
        443u16,
    ),
)
b.push_alpn(std.bytes.of_str("h2").view_of())?
b.push_authority(std.bytes.of_str("api.example.com").view_of())?
b.push_ssl(socks_proxy_wire.PP2_CLIENT_SSL, 0u32, sub.as_bytes())?
b.with_crc32c()?
let wire: Vec<u8> = b.finish()?
```

### Parse & Encode SOCKS4a and SOCKS5 (RFC 1928 / RFC 1929 / UDP Relay)

```blood
// SOCKS4a domain request
let s4a_wire: Vec<u8> = socks_proxy_wire.encode_socks4a_request(
    .Connect,
    std.bytes.of_str("example.com").view_of(),
    443u16,
    [],
)?
let s4a: socks_proxy_wire.Socks4Request = socks_proxy_wire.parse_socks4_request(s4a_wire.view_of())?

// SOCKS5 CONNECT + UDP relay header (zero allocations)
let s5_wire: Vec<u8> = socks_proxy_wire.encode_socks5_request(
    .Connect,
    .Domain(std.bytes.of_str("api.example.com").view_of()),
    443u16,
)?
let s5: socks_proxy_wire.Socks5Request = socks_proxy_wire.parse_socks5_request(s5_wire.view_of())?

let udp_wire: Vec<u8> = socks_proxy_wire.encode_socks5_udp(
    0u8,
    .Ipv4(socks_proxy_wire.Ipv4Addr.new(8u8, 8u8, 8u8, 8u8)),
    53u16,
    payload,
)?
let udp: socks_proxy_wire.Socks5UdpHeader = socks_proxy_wire.parse_socks5_udp(udp_wire.view_of())?
```

## Protocol Coverage & Parity

| Protocol / Feature | `socks_proxy_wire` (`v0.1.0`) | `misalcedo/ppp` (`2.3.0`) | Notes |
|---|---|---|---|
| PROXY v1 strict text (`TCP4`, `TCP6`, `UNKNOWN`) | Full (zero-alloc) | Full | Exact 107-byte limit, no leading zeros, `\r\n`, streaming `Incomplete` |
| PROXY v1 canonical encoder | Full (`encode_v1` / `encode_v1_into`) | `Display` | RFC 5952 canonical IPv6 compression |
| PROXY v2 binary (`LOCAL`/`PROXY`, `UNSPEC`/`INET`/`INET6`/`UNIX`, `UNSPEC`/`STREAM`/`DGRAM`) | Full (zero-alloc) | Full | Compact 56-byte `V2Header`; UNIX slots borrowed zero-copy |
| PROXY v2 `TlvIter` (`@derive(Copy)`) | Full (zero-alloc) | `TypeLengthValues` | Raw & typed TLV parsing with truncation/leftover errors |
| PROXY v2 typed TLVs (`ALPN`, `Authority`, `NoOp`, `UniqueId`, `NetNs`, `Custom`) | Full | Raw `Type` constants | Zero-copy slices |
| PROXY v2 `PP2_TYPE_CRC32C` (`0x03`) verify & auto-emit | Full (`std.hash.crc32c`) | Raw bytes only | Zero-alloc 3-chunk Castagnoli CRC32C; works anywhere in TLV list |
| PROXY v2 `PP2_TYPE_SSL` (`0x20`) + sub-TLVs (`0x21..0x25`) | Full (`SslTlv` + `SslSubTlvBuilder`) | Raw bytes only | Parses flags, `verify`, and nested sub-TLVs zero-alloc |
| PROXY v2 AWS PrivateLink (`0xEA` / subtype `0x01`) | Full (`AwsVpcEndpointId`) | Raw bytes only | Decodes `vpce-*` payload zero-copy |
| Auto-detect v1 / v2 (`parse_header` / `parse_header_status`) | Full | `HeaderResult::parse` | O(1) first-byte dispatch (`0x0D` vs `0x50`) |
| SOCKS4 & SOCKS4a (`CONNECT`, `BIND`, `0.0.0.x` domain, replies `90..93`) | Full (zero-alloc) | N/A | Bounded NUL scanning (`255` B cap) |
| SOCKS5 RFC 1928 (`MethodSelection`, `Request`, `Reply`, `UdpHeader`) | Full (zero-alloc) | N/A | IPv4, Domain, IPv6; strict `RSV == 0` |
| SOCKS5 RFC 1929 (`UsernamePassword` request & reply) | Full (zero-alloc) | N/A | Version `0x01` subnegotiation |

## Known Limitations

- Sans-I/O wire codec only: socket I/O, DNS resolution, TLS handshakes, and GSS-API token exchange (RFC 1961) are intentionally left to the caller's transport layer to keep `caps: []` and `wasm32-unknown-unknown` compatibility.
- Vendor-specific HAProxy v2 TLVs outside AWS VPC Endpoint ID (`0xEA` subtype `0x01`) — such as Azure LinkID (`0xEE`) or GCP PSC Connection ID (`0xE0`) — are surfaced losslessly via `Tlv.Custom { kind, value }`.

## Verification

```sh
blood check
blood test --engine vm
blood lint
```

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `ppp` 2.3.0 using identical fixtures, identical FNV-1a 64-bit output checksums (`7386938841995225082`), ABBA interleaving, and `5×` liveness gates. Full harness and all 124 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 124-socks-proxy-wire Benchmark Workload (HAProxy PROXY Protocol v1 & v2 Auto-Detect + TLV Walk + CRC32C Verification)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.172 ms/call | 0.312 ms/call | **Blood 1.82× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 1924 KiB | 2200 KiB | -13% |
| **Native ELF binary** (stripped release) | 180.9 KiB | 312.8 KiB | -42% |
| **Release build time** (cold) | 1.8s | 3.7s | 2.1× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 0.200 ms/call | 0.424 ms/call | **Blood 2.13× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 47.9 KiB / **33.0 KiB** | 35.1 KiB / 14.8 KiB | +122% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 41.9 KiB / **33.5 KiB** | 28.5 KiB / 13.8 KiB | +142% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=28 executed=28 passed=28 failed=0 skipped=0 refused=0` (0.91s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 1.82× faster natively** (`0.172 ms` vs `0.312 ms`) and **Blood is 2.13× faster in WASM32** (+142% `Oz` gz), with `0 unsafe`, `caps: []`, -42% native ELF, and -13% Peak RSS.
<!-- blood-libs:benchmarks:end -->

<!-- blood-libs:sponsor:start -->
## Sponsor

<p align="center">
  <a href="https://nerdofertas.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg">
      <img alt="Maintained and sponsored by Nerd Ofertas (nerdofertas.com)" src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg" width="100%">
    </picture>
  </a>
</p>

Maintained and sponsored by [Nerd Ofertas](https://nerdofertas.com/).
<!-- blood-libs:sponsor:end -->

## License & Credits

Licensed under the **Apache License, Version 2.0** (see [LICENSE](LICENSE)).
See [NOTICE.md](NOTICE.md) for upstream specification and `misalcedo/ppp` attribution.
