# Module map

## Capabilities

Distribution `tigr_wireguard` exposes `import wireguard`.

| Capability | Public API | Verified targets |
| --- | --- | --- |

## Source ownership

## Dependencies

- No import edges found.
# Module map

This first release ports the strict WireGuard wire-message framing layer: common
header validation, initiation/response encoders, and transport counter/ciphertext
framing. It deliberately does not claim to implement the cryptographic Noise
IKpsk2 state machine or a UDP device.

Reference implementations consulted:

- `WireGuard/wireguard-go`, MIT: message layouts and little-endian fields.
- `cloudflare/boringtun`, BSD-3-Clause: Rust userspace implementation and packet
  boundary behavior.
