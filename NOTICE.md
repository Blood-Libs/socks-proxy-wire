# NOTICE

`socks_proxy_wire` (`Blood-Libs/socks-proxy-wire`) is an independent, clean-room pure Blood
implementation of the HAProxy PROXY Protocol v1 & v2 (including TLV vectors, SSL sub-TLVs,
AWS PrivateLink VPC Endpoint ID, and CRC32C checksum verification) and the SOCKS4 / SOCKS4a /
SOCKS5 wire protocols (handshake, Username/Password authentication, TCP/BIND/UDP Associate
requests & replies, and UDP relay headers).

## Upstream Reference & Specifications Studied

- **Rust crate reference:** `ppp` `2.3.0` (`misalcedo/ppp`)
  - **Repository:** <https://github.com/misalcedo/ppp>
  - **Commit SHA studied:** `4564452474b1f080adb71c813f7c81aae81976d9` (2026-04-29)
  - **Original Author:** Miguel D. Salcedo (`miguel@salcedo.cc`)
  - **Original License:** Apache License, Version 2.0
  - **Files studied for wire parity and edge-case semantics:**
    - `src/lib.rs`, `src/ip.rs`
    - `src/v1/{mod.rs,model.rs,error.rs}`
    - `src/v2/{mod.rs,model.rs,error.rs,builder.rs}`
- **Protocol Specifications:**
  - HAProxy PROXY Protocol Version 1 & 2 (`https://www.haproxy.org/download/2.9/doc/proxy-protocol.txt`)
  - AWS Network Load Balancer Proxy Protocol v2 PrivateLink TLV (`PP2_TYPE_AWS = 0xEA`, `PP2_SUBTYPE_AWS_VPCE_ID = 0x01`)
  - SOCKS4 & SOCKS4a Protocol Specifications (Ying-Da Lee / Tor Project)
  - IETF RFC 1928 — SOCKS Protocol Version 5
  - IETF RFC 1929 — Username/Password Authentication for SOCKS V5
  - IETF RFC 4291 & RFC 5952 — IPv6 Addressing Architecture and Canonical Text Representation
  - IETF RFC 3720 / RFC 4960 — Castagnoli CRC-32C

This repository contains no code copied verbatim from `misalcedo/ppp`; all Blood source files
are original implementations written to conform byte-for-byte with the HAProxy PROXY Protocol
and SOCKS4/4a/5 wire specifications and are licensed under the Apache License, Version 2.0
(see `LICENSE`).
