# Changelog

All notable changes to `socks_proxy_wire` will be documented in this file.

## [0.1.0] - 2026-12-31

### Added
- **Error taxonomy & streaming outcomes (`error.blood`):**
  - Zero-allocation `@derive(Copy, Eq, Show)` `ProxyError`, `SocksError`, and three-way
    `ParseStatus<T>` (`.Complete { header, consumed }` / `.Incomplete { needed }` / `.Error`).
- **Network address & span primitives (`addr.blood`):**
  - `@derive(Copy, Eq, Show)` `ByteSpan`, `Ipv4Addr`, `Ipv6Addr`, `Ipv4Pair`, and `Ipv6Pair`.
  - Strict zero-allocation ASCII parsers `parse_ipv4_bytes` (rejects leading zeros),
    `parse_ipv6_bytes` (full RFC 4291 with `::` compression and IPv4-embedded suffixes), and
    `parse_port_bytes` (`0..=65535`, no leading zeros), plus canonical RFC 5952 IPv6 formatting.
- **HAProxy PROXY Protocol v1 (`proxy_v1.blood`):**
  - Strict zero-allocation parser `parse_v1` / `parse_v1_status` supporting `TCP4`, `TCP6`, and
    `UNKNOWN` with 107-byte ceiling, exact `"PROXY "` prefix, single-space separation, `\r\n`
    framing, and streaming `Incomplete` classification.
  - Canonical encoders `encode_v1`, `encode_v1_into`, and `encode_v1_str`.
- **HAProxy PROXY Protocol v2 (`proxy_v2.blood`):**
  - Zero-allocation `parse_v2` (word-load 12-byte signature verification, compact 56-byte
    `@derive(Copy)` `V2Header`, zero-copy UNIX socket slot slices).
  - Zero-allocation `@derive(Copy)` `TlvIter` and typed `Tlv` decoder supporting `ALPN (0x01)`,
    `Authority (0x02)`, `CRC32C (0x03)` with zero-alloc Castagnoli verification via
    `std.hash.crc32c` / `std.hash.crc32c_from`, `NoOp (0x04)`, `UniqueId (0x05)`, `SSL (0x20)`
    plus sub-TLVs (`0x21..0x25`), `NetNs (0x30)`, `AwsVpcEndpointId (0xEA / 0x01)`, and `Custom`.
  - Auto-detecting `parse_header` / `parse_header_status` across v1 and v2.
  - Single-pass `V2Builder`, `SslSubTlvBuilder`, and `encode_v2` with automatic `PP2_TYPE_CRC32C`
    computation and patching.
- **SOCKS4 / SOCKS4a (`socks4.blood`):**
  - Zero-allocation `parse_socks4_request` (with automatic `0.0.0.x` SOCKS4a domain extension),
    `parse_socks4_reply`, and complete encoders for CONNECT/BIND requests and replies (`90..93`).
- **SOCKS5 (`socks5.blood`):**
  - Zero-allocation parsers and encoders for RFC 1928 method selection, RFC 1929 Username/Password
    authentication, zero-copy `Socks5Address` (`IPv4`, `Domain`, `IPv6`), `Socks5Request`,
    `Socks5Reply` (`0x00..=0x08`), and `Socks5UdpHeader` UDP relay datagrams.
- **Verification suite:**
  - 28 unit, `@budget(max_heap_allocs: 0)`, `std.Tape` property round-trip, and zero-trap fuzz
    tests across `proxy_v1_tests.blood`, `proxy_v2_tests.blood`, `socks_tests.blood`, and
    `property_tests.blood`.
