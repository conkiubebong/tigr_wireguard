# tigr_wireguard

This release provides strict, sans-IO WireGuard message framing. It validates
reserved header bits and lengths and leaves cryptographic state, key storage and
UDP I/O to the caller. See [wireguard/docs/README.md](wireguard/docs/README.md).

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
