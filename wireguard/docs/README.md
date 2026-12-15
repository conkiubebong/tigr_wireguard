# WireGuard framing

`decode_header` validates the four-byte type/reserved prefix and sender index.
`encode_initiation` and `encode_response` assemble fixed-size handshake frames
from already-authenticated opaque fields. `encode_transport` and
`decode_transport` handle the receiver index, 64-bit little-endian counter and
ciphertext bytes.

This is not a complete VPN implementation. It does not generate keys, perform
Noise IKpsk2, calculate MACs/cookies, replay-protect counters, or open sockets.
Callers must supply those security properties from a reviewed session layer.
