# Changelog

All notable changes to this package are documented in this file.
The format follows Keep a Changelog, and versions follow semantic versioning.

## [Unreleased]

### Security

- Metadata hardening: `encode_metadata` refuses reserved `grpc-*` keys,
  control bytes (CR/LF), and oversize keys/values;
  `validate_metadata_pairs` / `validate_user_metadata` cap pair count,
  value, and total size and refuse duplicate `authorization`/`grpc-*`
  keys instead of first-wins; `parse_status` refuses duplicate or
  non-canonical `grpc-status`. Base64 padding is strict (trailing only,
  zero trailing bits).
- Deadlines: strict canonical `grpc-timeout` parsing, saturating
  encode arithmetic, exact capped nanosecond decode, and a `Deadline`
  type with server-side clamping, expiry checks, and propagation.
- Framing bounds: `FrameDecoder.push` now returns `Result` and refuses
  to buffer past a cap (16 MiB default); `decode_frames` is bounded by
  frame count and total payload; examples use `encode_frame_checked`.
- Method paths validate every segment as a proto identifier
  (`method_path_checked`; `method_path` fails closed to `""`), and
  content-type checks are exact allowlists instead of prefixes.
- Auth/compression/TLS gates: `bearer_token`, `authorize_method`,
  `check_frame_compression`, `check_decompressed_size`, `require_tls`,
  with a normative integration contract in the README.
- Wire amplification caps: `decode_fields` defaults to 10,000 fields
  per message, packed decoders cap element counts, and
  `decode_fields_at_depth` gates nested-message recursion at depth 100.
- Test suite grows from 39 to 47 tests, the new ones negative
  hardening cases for each bound above.

- Library shape for registry listing (bloodbank): removed `entry` from the
  library manifest, declared `caps: []` (smallest true set; see manifest),
  moved the example program to the `examples/` workspace member, and pinned
  the toolchain in `workspace.blood`.

## [0.1.0] - 2026-12-31

### Added

- Protocol Buffers wire codec in pure Blood: varint, zigzag, fixed32/64,
  float/double, length-delimited and packed repeated fields, a strict
  reader, and a generic field list that preserves unknown fields.
- `.proto` schema parser covering messages, enums, services with
  streaming rpc, maps, oneofs, reserved ranges and names, and options,
  with structural validation and a dispatch table.
- gRPC message framing with an incremental decoder and a configurable
  message size limit, all 17 status codes, status trailers with
  `grpc-message` percent-encoding, metadata key and binary value rules,
  `grpc-timeout` values, method paths, and Timestamp/Duration shapes.

Transport scope: the package works at the message layer. HTTP/2 itself
(header compression, stream multiplexing, flow control, TLS/ALPN) and
payload compression belong to the transport it is paired with.

Tested with Blood toolchain 0.0.28.
