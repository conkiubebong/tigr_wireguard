# WireGuard framing

`decode_header` validates the four-byte type/reserved prefix and sender index.
`encode_initiation` and `encode_response` assemble fixed-size handshake frames
from already-authenticated opaque fields. `encode_transport` and
`decode_transport` handle the receiver index, 64-bit little-endian counter and
ciphertext bytes.

`WireGuardInitiator` and `WireGuardResponder` implement the sans-IO IKpsk2
handshake core with caller-supplied static/ephemeral keys and PSK. The returned
split keys are ready for a separate transport layer. This is not a complete VPN
device: MAC1/MAC2, cookies, replay windows, endpoint timers and socket I/O remain
outside this module and must be supplied by a reviewed session layer.
