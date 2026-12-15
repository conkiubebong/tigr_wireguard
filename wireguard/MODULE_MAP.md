# Module map

## Capabilities

Distribution `tigr_wireguard` exposes `import wireguard`.

| Capability | Public API | Verified targets |
| --- | --- | --- |

## Source ownership

## Dependencies

- No import edges found.
# Module map

This release ports strict WireGuard wire-message framing and the core two-message
Noise IKpsk2 transcript: protocol hashing, BLAKE2s KDF2/KDF3, X25519 DH,
ChaCha20-Poly1305 encrypted static/timestamp fields, PSK mixing, and split keys.
UDP device I/O, replay windows, cookies/MAC1/MAC2 and endpoint timers remain
caller-owned.

Reference implementations consulted:

- `WireGuard/wireguard-go`, MIT: message layouts and little-endian fields.
- `cloudflare/boringtun`, BSD-3-Clause: Rust userspace implementation and packet
  boundary behavior.
