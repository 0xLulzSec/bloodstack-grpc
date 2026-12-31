# Changelog

All notable changes to this package are documented in this file.
The format follows Keep a Changelog, and versions follow semantic versioning.

## [Unreleased]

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
