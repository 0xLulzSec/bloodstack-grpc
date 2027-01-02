# Changelog

All notable changes to this package are documented in this file.
The format follows Keep a Changelog, and versions follow semantic versioning.

## [Unreleased]

## [0.1.3] - 2027-01-02

### Changed

- Workspace toolchain pin moved from Blood 0.0.29 to Blood 0.0.30; package patch version bumped for the 0.0.30 retest. SHA256SUMS regenerated (workflow file excluded; it is landed separately).

## [0.1.2] - 2027-01-01

### Changed

- Workspace toolchain pin moved from Blood 0.0.28 to Blood 0.0.29; package patch version bumped for the 0.0.29 retest. SHA256SUMS regenerated (workflow file excluded; it is landed separately).

## [0.1.1] - 2027-01-01

### Added

- NOTICE file with copyright and license attribution, added after the v0.1.0 tag; patch release so the tagged tree carries it.


## [0.1.0] - 2026-12-31

### Security

- Differential review round 8 (residual transport / message),
  reviewed against a defensive ethical-hacking checklist
  methodology (API4 unrestricted resource consumption, parser
  differentials, header/trailer smuggling); no external repository
  code was installed or run. The transport-owned metadata family
  now also covers the HTTP/2 pseudo-headers (`:method`, `:path`,
  `:scheme`, `:authority`, `:status`), residual proxy-trust
  spellings (bare `x-forwarded`, `cf-connecting-ip`,
  `true-client-ip`, `x-client-ip`, `x-cluster-client-ip`,
  `fastly-client-ip`, `x-original-host`, `x-host`, `referrer`,
  `accept`, `via`), `x-envoy-*` mesh-internal keys, and
  response/security headers (`access-control-*`, `cache-control`,
  `location`, `content-security-policy`,
  `strict-transport-security`, `x-frame-options`,
  `x-content-type-options`, `referrer-policy`,
  `permissions-policy`, `cross-origin-*-policy`): user metadata
  and trailer frames may no longer carry them, inbound duplicates
  are refused. Trace context (`traceparent`, `tracestate`,
  `x-amzn-trace-id`, `x-b3-*`) stays legal once as user metadata
  but duplicates/variant spellings are now refused. New
  `check_content_type_from_metadata` / `check_te_from_metadata`
  refuse missing/duplicate/variant content-type and any `te` that
  is not exactly one `trailers`, instead of a first-wins lookup;
  content-type and loopback checks no longer trim edge whitespace
  into acceptance. `grpc_message_decode` caps its input at
  `MAX_METADATA_VALUE_BYTES` standalone, and
  `status_trailers_checked` refuses an over-cap message before
  percent-encoding it. `parse_status` validates
  `grpc-status-details-bin` (one canonical strict-base64 value).
  `FrameDecoder.finish` / `GrpcWebFrameDecoder.finish` refuse a
  truncated, undrained, poisoned, or (gRPC-Web) trailer-less
  stream instead of letting `close()` read as a clean end, and
  `decode_grpc_web_frames` now requires its trailer frame (empty
  and data-only bodies are refused, as the README already
  promised). Breaking: user metadata/trailer frames carrying the
  newly transport-owned keys, duplicate trace context,
  edge-whitespace content-type/loopback values, over-cap
  standalone `grpc-message` decodes, garbage/duplicate
  status-details, and trailer-less gRPC-Web bodies are now
  refused. Test suite grows from 104 to 109 tests.
- Audit fix: metadata-key lowercasing/family normalisation and
  proto `json_name_for` no longer panic on non-ASCII input;
  `.proto` nested-message parsing and validation are depth-capped
  (100, matching protobuf) instead of recursing without bound;
  high-byte `\x`/octal escapes in proto string literals are an
  error instead of being silently dropped. (Base64 trailing-bit
  canonicalisation and Timestamp/Duration last-wins + wire-type
  checks were already in place and are pinned by tests.)

- Differential review round 7 (residual transport / authz / error
  disclosure), reviewed against a defensive ethical-hacking
  checklist methodology (request-smuggling / header injection,
  broken function-level authorization and information disclosure,
  verbose-error / log-injection); no external repository code was
  installed or run. The transport-owned metadata family now also
  covers `content-encoding` / `accept-encoding`, the proxy-trust
  headers (`forwarded`, `x-forwarded-*`, `x-real-ip`,
  `x-original-url`, `x-rewrite-url`, `x-*-method-override`),
  browser-owned `origin` / `referer`, and the
  `www-authenticate` / `proxy-authenticate` challenges, in any
  casing / `_` / `.` / `-bin` spelling: user metadata may no longer
  carry them and inbound duplicates are refused. The API-key
  credential headers (`x-api-key`, `api-key`, `x-auth-token`) stay
  legal once as user metadata but are now sensitive, so duplicates
  and variant spellings are refused instead of resolved first-wins.
  Channelz (`is_channelz_method`, the whole
  `/grpc.channelz.v1.Channelz/` service) joins reflection as
  deny-by-default: it is never any-authenticated and needs an
  explicit scope. New `check_frame_compression_from_metadata`
  refuses duplicate or variant-spelled `grpc-encoding` (and values
  the metadata gate would refuse) instead of a first-wins lookup.
  `encode_grpc_web_trailer_payload` refuses transport-owned, other
  reserved `grpc-*`, and credential keys in a trailer frame (only
  `grpc-status`, `grpc-message`, and ordinary custom trailers may
  be emitted). Proto parser/validation error echo is capped at
  `MAX_ERROR_ECHO_BYTES` and sanitised like every other caller-input
  echo (a 100 kB schema token previously amplified verbatim into
  the error, and a decoded newline in a syntax/json_name string
  could inject a log line). Breaking: user metadata carrying the
  newly transport-owned keys, inbound duplicates of them or of the
  API-key headers, any-authenticated channelz access, and trailer
  frames carrying transport/reserved/credential pairs are now
  refused; proto error text truncates echoes past 64 bytes. Test
  suite grows from 96 to 101 tests.
- Selective port of the remaining probe findings (RetryBudget
  kept; no duplicate RetryPolicy): transport-owned
  metadata keys (`cookie`, `set-cookie`, `proxy-authorization`,
  `content-type`, `host`, `te`, `connection`, `keep-alive`,
  `proxy-connection`, `transfer-encoding`, `upgrade`,
  `content-length`, `trailer`, `user-agent`, plus `grpc-*`, in any
  casing / `_` / `.` / `-bin` spelling; new
  `is_transport_metadata_key` / `is_sensitive_metadata_key`) are
  refused in user metadata by `validate_user_metadata` and
  `encode_metadata`, and duplicate sensitive keys (now including
  `cookie` and `proxy-authorization`) are refused inbound by
  `validate_metadata_pairs`. `authorize_method` with an empty
  required scope now fails closed; any-authenticated access needs
  the explicit `authorize_method_any_authenticated` opt-in (or
  `allow_any_authenticated` on `authorize_method_options`), and
  reflection is never any-authenticated. Error messages are
  generic (no subject/scope/method echo) and every other echo of
  caller/peer input is capped at `MAX_ERROR_ECHO_BYTES` (64) and
  sanitised against log injection. Breaking: user metadata may no
  longer carry transport headers, and an empty required scope no
  longer grants any authenticated principal. Test suite grows from
  93 to 96 tests.

- Differential review round 6 (status-message percent-encoding,
  metadata value control chars, deadline propagation remaining,
  retry jitter deterministic seed, flow window split fairness),
  reviewed against a defensive ethical-hacking checklist
  methodology (input validation / parser differentials, header/log
  injection, resource exhaustion / retry amplification, API4
  unrestricted resource consumption); no external repository code
  was installed or run. `grpc_message_decode` now refuses a literal
  leading/trailing space (it must arrive as `%20`, as the encoder
  emits), closing a disagreement where `parse_status` accepted a
  trailer `validate_metadata_pairs` refused and a trimming hop read
  a third message; truncated/non-hex escapes, decoded NUL, and
  percent-decoded invalid UTF-8 (overlong/surrogate/truncated) are
  regression-tested, as is decode-exactly-once. Metadata control
  chars are swept byte by byte (every C0 control, DEL, non-ASCII on
  encode; tab/ESC/DEL/non-ASCII on decode and whole-block
  validation; controls inside `-bin` base64 text), with `-bin`
  payloads still free to hold any byte. New gates:
  `Deadline.propagate_checked` (refuses expired parent, zero budget,
  or remaining below a minimum usable budget before downstream
  dispatch; child never later than parent),
  `RetryBudget.authorize_retry_seeded` + `retry_jitter_micros`
  (deterministic splitmix64 jitter in [0, backoff) from seed and
  attempt, added on top of the exponential floor, charged against
  the deadline-fit check; seed per logical call, fixed seed only
  for tests/replays), and `FlowControlWindow.split_fair` /
  `fair_share` (one fair share of the remaining streams, remainder
  conserved, zero-share and too-small-window refusals change
  nothing, poisoned windows cannot split). Test suite grows from
  88 to 93 tests. Breaking change: a `grpc-message` with a literal
  edge space is now refused on decode (percent-encoded `%20` edge
  spaces are unaffected).

### Security

- Differential review round 5 (metadata family smuggling,
  reflection disclosure, interceptor method encoding, retry
  amplification, flow control, trailer injection, deadline-header
  overflow, compression-bomb aggregate boundary), reviewed against
  a defensive ethical-hacking checklist methodology (input
  validation / parser differentials, authentication and
  authorization bypass, information disclosure, resource
  exhaustion); the checklist file was absent at the start of the
  review and present by the end, when its gRPC / header-injection /
  request-smuggling / API4-API5 / idempotency-retry / zip-bomb
  items were mapped onto the findings; no external repository code
  was installed or run. Metadata keys are now classified by family -- the name a
  normalising hop can turn them into (`_` / `.` rewritten to `-`,
  trailing `-bin` stripped): sensitive families (`authorization`,
  `content-type`, `te`, `host`, `grpc-*`) may only appear in
  canonical spelling (plus a single `authorization-bin`) and never
  twice across spellings, so `authorization` + `authorization-bin`,
  `grpc-status` + `grpc_status`, and a lone `grpc-status-bin` /
  `content-type-bin` / `authorization_bin` are all refused by
  `validate_metadata_pairs`, `encode_metadata`,
  `decode_metadata_value`, `bearer_token`, `parse_status`, and
  `Deadline.from_metadata`; `is_reserved_metadata_key` /
  `is_binary_metadata_key` classify by family too.
  `authorize_method` now requires the canonical
  `/package.Service/Method` path (percent-encoded, trailing-slash,
  and dot-segment spellings are denied even when a scope matches
  them verbatim), a non-empty subject, and -- via the new
  `is_reflection_method` -- an explicit scope for server
  reflection, which is never open to any authenticated principal.
  Trailer-payload encoding refuses a status-less payload instead
  of manufacturing a trailer every parser rejects. New gates:
  `RetryBudget` (attempt ceiling 5, default 3 including the first
  attempt; idempotent methods and `is_retryable_status` statuses
  only; floored/capped exponential backoff; deadline-fit check;
  poisoning refusals) and `FlowControlWindow` (65535 initial,
  2^31-1 maximum, consume-before-buffer, replenish-after-consume,
  split conserves credit, violations poison). Compression:
  `StreamBudget.accept_decompressed` /
  `accept_decompressed_with_ratio` charge the aggregate stream
  budget the decompressed size with the ratio bound to the frame,
  closing the aggregate-expansion path `accept_frame` (wire bytes)
  left open; ratio and deadline-header boundaries (exact cap,
  wire maximum `99999999H`, one digit past) are regression-tested.
  Test suite grows from 81 to 88 tests.
  Breaking changes: non-canonical sensitive metadata spellings and
  cross-spelling sensitive duplicates are refused (including a
  lone `host-bin`/`te-bin`/`content-type-bin`, previously accepted
  singly); `is_binary_metadata_key("x_bin")` is now true, so such
  keys encode as binary; `authorize_method` denies non-canonical
  methods, empty subjects, and reflection under an empty required
  scope; trailer-payload encoding requires `grpc-status`.

### Security

- Differential review round 4 (ratio-cap default, gRPC-Web streaming,
  `-bin` variants, deadline propagation, status mapping, unknown
  fields, group depth, per-stream aggregate): the decompression
  ratio bound is now the default instead of opt-in --
  `DecompressionCap.default(compressed_bytes)` and
  `DecompressionCap.for_frame` / `for_frame_limit` (ratio bound to
  the frame's own payload length) apply 100:1, the ratio-less form
  is renamed `absolute_only`, and `check_decompressed_size_with_ratio`
  is the post-hoc form with the ceiling. gRPC-Web gets streaming
  decoders: `GrpcWebTextDecoder` (chunks may split a base64 quantum
  anywhere, including inside padding; at most 3 chars buffered,
  aggregate decoded cap, poisoning) and `GrpcWebFrameDecoder`
  (trailer last and unique as frames arrive). Every incremental
  frame decoder now carries an aggregate per-stream budget by
  default (16,384 messages / 64 MiB payload, raised explicitly via
  `with_budget`), since per-message caps alone let a peer send
  individually legal frames forever; `StreamBudget.accept_frame` /
  `accept_grpc_web_frame` bind the size to the frame. Metadata:
  ASCII values with leading/trailing spaces are refused (HTTP hops
  trim optional whitespace), duplicate sensitive keys in `-bin`
  spelling (`authorization-bin` and friends) are refused like the
  plain spelling, and status messages percent-encode edge spaces.
  Deadline propagation rounds down (`encode_timeout_micros_floor`,
  used by `timeout_header`) so a downstream hop never receives a
  later deadline than the parent holds -- the round-up form turned
  100000001u remaining into 101S -- and the `Deadline` expiry
  instant is private so it cannot be hand-built past the clamps.
  Status: `grpc_status_to_http_status` adds the google.rpc reverse
  table, `parse_status` maps a canonical unknown code to UNKNOWN
  with its message preserved (reference-client behaviour) instead
  of failing, `status_trailers_checked` refuses NUL/oversize
  messages, and trailer-payload encoding validates the status
  semantics so this side never emits a trailer its own parser
  refuses. Unknown fields/groups: group nesting spends from the
  shared depth budget (`decode_fields_at_depth`,
  `encode_fields_checked` counts the outer group, so it no longer
  emits 101-deep groups its own decoder rejects), and a preserved
  group body larger than the per-message field cap still
  re-encodes through the checked encoder. Test suite grows from
  73 to 81 tests.
  Breaking changes: `DecompressionCap.new` is removed (renamed
  `absolute_only`) and `DecompressionCap.default()` now requires
  the compressed size; `FrameDecoder` (and the new
  `GrpcWebFrameDecoder`) refuse past the default aggregate stream
  budget unless `with_budget` raises it; `parse_status` returns
  UNKNOWN for canonical codes 17..99 instead of an error;
  metadata values with edge spaces and duplicate sensitive `-bin`
  keys are now refused; `Deadline` can no longer be constructed
  or read field-directly (use `expires_at()`); group nesting at
  embedded-message depth is stricter (shared budget);
  `grpc_message_encode` percent-encodes leading/trailing spaces.

### Security

- Differential review round 3 (gRPC-Web text, trailer payloads,
  decompression ratio, budget cloning, padded varints):
  `application/grpc-web-text` gets a real codec
  (`encode_grpc_web_text`, `decode_grpc_web_text`,
  `decode_grpc_web_text_frames`) that accepts chunked base64 padding
  at flush boundaries but rejects whitespace, line wrapping, and
  URL-safe alphabets instead of skipping them, with the decoded size
  capped per segment; `decode_grpc_web_frames` requires the trailer
  frame to be last and unique. Trailer payloads are parsed only by
  `parse_grpc_web_trailer_payload` / `parse_grpc_web_status` (CRLF
  only, no blank-line or obs-fold smuggling, duplicate `grpc-status`
  refused) and emitted under the same validation. `DecompressionCap`
  gains a ratio ceiling (`with_ratio`, `default_with_ratio`,
  `check_decompression_ratio`; 100:1 default) so a tiny compressed
  frame cannot expand to the full message cap. `StreamBudget`,
  `DecompressionCap`, `CancelToken`, and `FrameDecoder` are now
  linear types: cloning a budget/cap/token/decoder no longer
  compiles (each clone previously admitted the full allowance, stayed
  uncancelled, or resynced past poison); sharing is by `split()`,
  which conserves the total allowance, and each value is consumed
  with `close()` -- a breaking change for callers that dropped these
  values. Canonical-varint strict mode (`decode_varint_canonical`,
  `Reader.varint_canonical`, `decode_fields_canonical`,
  `decode_packed_varint_canonical`) rejects padded encodings in
  tags, values, length prefixes, packed elements, and inside groups,
  for hashed/signed/deduplicated bytes; default decoding stays
  protobuf-lenient. Test suite grows from 68 to 73 tests.

### Security

- Differential review round 2 (streaming/decompression caps, frame
  flags, metadata key case, timeout units, status mapping, unknown
  fields): added cumulative `DecompressionCap` (chunk-by-chunk,
  poisoning, overflow-safe) and per-call `StreamBudget`, since a
  final-size check alone cannot stop a zip bomb before allocation;
  reserved frame flag bits are rejected on the first byte and
  gRPC-Web's `0x80` trailer frame gets a distinct API that refuses
  `0x81`; `is_reserved_metadata_key` / `is_binary_metadata_key` are
  case-insensitive so `Grpc-Status` / `AUTH-BIN` cannot spoof past a
  filter; timeout encoding rounds up through seconds/minutes/hours
  instead of jumping to `99999999H` (a ~3-year budget encoded as
  ~11400 years), with exact `encode_timeout_nanos`; added
  `status_from_number_or_unknown` and the gRPC
  `http_status_to_grpc_status` table; unknown proto2 groups are
  preserved verbatim as `Field.Group` (validated, depth- and
  field-count-capped) instead of rejecting the whole message,
  reserved field numbers 19000..19999 are rejected on decode as on
  encode, and `encode_fields_checked` stops hand-built invalid
  fields from wrapping/truncating onto the wire. Test suite grows
  from 60 to 68 tests.

### Security

- Differential-review hardening (framing/metadata/deadline/cancel/
  compression/auth): `FrameDecoder` poisons after a malformed frame so
  a stream cannot resync onto attacker-chosen boundaries; unpadded
  base64 now enforces zero trailing bits like the padded form; ASCII
  metadata values are 0x20..0x7E only and raw `-bin` values are capped
  so their base64 form fits the wire cap; duplicate
  `content-type`/`te`/`host` metadata is refused like duplicate
  `authorization`; `grpc-message` decoding rejects literal controls,
  non-ASCII, decoded NUL, and oversize values; method paths are capped
  at 1024 bytes; bearer tokens must match the RFC 6750 b64token
  charset; an empty method or empty scope never authorises; an empty
  `grpc-encoding` is never negotiated; Timestamp/Duration decoding
  rejects wrong wire types, applies protobuf last-wins, and enforces
  spec ranges. Added `Deadline.from_metadata` (duplicate
  `grpc-timeout` refused), a one-way `CancelToken` with
  `check_call_active`, and checked Timestamp/Duration encoders.
  Test suite grows from 47 to 60 tests.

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

### Known limitations

- Message layer only: HTTP/2 itself (HPACK header compression, stream
  multiplexing, flow control, TLS/ALPN), sockets, and payload
  compression belong to the transport this package is paired with.

Tested with Blood toolchain 0.0.28.
