# tigr_wireguard

This release provides strict, sans-IO WireGuard message framing and a two-message
Noise IKpsk2 handshake core with BLAKE2s, X25519 and ChaCha20-Poly1305. UDP I/O,
replay windows and endpoint timers remain caller-owned. See
[wireguard/docs/README.md](wireguard/docs/README.md).

WireGuard packet codec and Noise IKpsk2 handshake primitives.

## Install

```sh
daomai install tigr_wireguard
```

## Import

```python
import wireguard
```

## Capabilities

- `blake2s`, `_kdf2`, `_kdf3`: WireGuard hash/KDF primitives.
- `WireGuardInitiator`/`WireGuardResponder`: sans-IO IKpsk2 handshake core.
- `encode_*`/`decode_*`: strict initiation, response and transport framing.

Runtime: DaoMai/Tigr on Windows x64. Dependencies: `tigr_aead` and
`tigr_x25519`. UDP sockets, MAC1/MAC2, cookies, replay windows and timers are
caller-owned.

## Origin

WireGuard/wireguard-go (MIT) and cloudflare/boringtun (BSD-3-Clause)
