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

## Origin

WireGuard/wireguard-go (MIT) and cloudflare/boringtun (BSD-3-Clause)
