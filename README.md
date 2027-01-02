# bloodstack-grpc

Protocol Buffers wire format, `.proto` schema parsing, gRPC message
framing, and HTTP/2 transport framing with HPACK in **pure Blood Lang**.
No FFI, no dependencies: one Blood package that encodes and decodes the
bytes gRPC actually puts on the wire -- length-prefixed messages inside
HTTP/2 DATA frames, header blocks, flow control -- reads the schema
those bytes came from, and builds the status trailers that finish
every call.

## What is in the package

| File | Contents |
|---|---|
| `wire.blood` | Protobuf wire codec: varint, zigzag, fixed32/64, float/double, length-delimited fields, packed repeated fields, a strict `Reader`, and a generic field list that preserves unknown fields |
| `proto.blood` | `.proto` parser (messages, enums, services, maps, oneofs, reserved ranges, options, streaming rpc) plus schema validation and a dispatch table |
| `grpc.blood` | Length-prefixed message frames, an incremental frame decoder, all 17 status codes, trailers, metadata rules, `grpc-timeout` values, method paths, and Timestamp/Duration shapes |
| `main.blood` | Runnable example: parse a schema, encode a message, frame it, decode it back |
| `http2.blood` | HTTP/2 framing (RFC 9113): client preface, SETTINGS, HEADERS/CONTINUATION, DATA, WINDOW_UPDATE flow control, PING, GOAWAY, RST_STREAM, stream state machine; HPACK (RFC 7541) encoder/decoder with dynamic table and Huffman; gRPC request/response/trailer header builders |
| `tests.blood` | 135 tests built on published encoding vectors (protobuf guide, RFC 7541 Appendix C), including negative hardening and adversarial framing tests |

## Install

No release tag exists yet for this package (local development version 0.1.2), so there is no pinned `blood pkg add github:…@vX.Y.Z` install to copy today. Clone the repository next to your project and vendor it as shown below.

Vendor the package next to your app and declare both in a workspace.
In `workspace.blood` at the common root:

```blood
Workspace {
    members: ["app", "bloodstack-grpc"]
    toolchain: "0.0.29"
}
```

In the app's `package.blood`:

```blood
Package {
    name: "app"
    version: "0.1.0"
    entry: "app.main"
    caps: [.Stdio]
    deps: [Dep { name: "bloodstack_grpc", caps: [] }]
}
```

Inside a workspace the toolchain pin lives in `workspace.blood`, so drop
the `toolchain` line from the vendored copy's `package.blood`.

Then call it through its namespace: `bloodstack_grpc.Writer.new()`,
`bloodstack_grpc.parse_proto(...)`, `bloodstack_grpc.encode_frame_checked(...)`.

## Quick start

Encode a message, frame it for one unary call, and read it back:

```blood
namespace app

pub fn main() needs { std.sys.Stdio } fails { std.sys.IoError } {
    // Order { id: "o-1", total_cents: 150 }
    let w = bloodstack_grpc.Writer.new()
    w.field_string(1, "o-1")
    w.field_int64(2, 150)
    let frame = match bloodstack_grpc.encode_frame_checked(
            w.bytes(), false, bloodstack_grpc.DEFAULT_MAX_MESSAGE_BYTES) {
        .Ok(f) => f,
        .Err(m) => {
            std.sys.Stdio.write_out("frame error: ${m}\n")?
            return
        },
    }
    std.sys.Stdio.write_out("${bloodstack_grpc.to_hex(frame)}\n")?
    // 00000000080a036f2d31109601

    match bloodstack_grpc.decode_frames(frame) {
        .Ok(frames) => match bloodstack_grpc.decode_fields(frames[0].payload) {
            .Ok(fields) => {
                let total = match bloodstack_grpc.last_varint_checked(fields, 2) {
                    .Ok(.Some(v)) => bloodstack_grpc.as_int64(v),
                    _ => 0,
                }
                std.sys.Stdio.write_out("total_cents=${total}\n")?
            },
            .Err(m) => std.sys.Stdio.write_out("error: ${m}\n")?,
        },
        .Err(m) => std.sys.Stdio.write_out("error: ${m}\n")?,
    }
}
```

Parse a schema and get the table a dispatcher is built from:

```blood
let file = bloodstack_grpc.parse_proto(schema_source)
match file {
    .Ok(f) => {
        for row in bloodstack_grpc.dispatch_table(f) {
            // row.0 = "/shop.v1.Orders/GetOrder", row.3 = "unary"
        }
    },
    .Err(m) => { /* m carries line and column */ },
}
```

Finish a call with status trailers, or read them on the client side:

```blood
let trailers = bloodstack_grpc.status_trailers(
    bloodstack_grpc.GrpcStatus.new(.NotFound, "user 42 gone"))
// [("grpc-status", "5"), ("grpc-message", "user 42 gone")]
let status = bloodstack_grpc.parse_status(trailers)
```

## Wire format

`Writer` covers every scalar type: `field_int32/int64` (negative values
take the canonical 10-byte form), `field_uint32/uint64`,
`field_sint32/sint64` (zigzag), `field_bool`, `field_enum`,
`field_fixed32/64`, `field_sfixed32/64`, `field_float`, `field_double`,
`field_string`, `field_bytes`, `field_message`, and packed repeated
variants (`field_packed_varint`, `field_packed_fixed32`,
`field_packed_float`, and friends).

`Reader` is the strict counterpart: it walks tags and values, skips
unknown fields by wire type, and rejects truncated input, varints longer
than 10 bytes, varints that overflow 64 bits, field number 0, field
numbers above 2^29−1, unknown wire types, length prefixes that overrun
the buffer, and string fields that are not valid UTF-8. Padded
(non-canonical) varints of at most 10 bytes are accepted, matching
reference decoders; where bytes are hashed, signed, or deduplicated,
`decode_varint_canonical` / `Reader.varint_canonical` /
`decode_fields_canonical` / `decode_packed_varint_canonical` reject
padded encodings in tags, values, length prefixes, packed elements,
and inside groups.

`decode_fields` (capped at 10,000 fields per message by default;
`decode_fields_limit` chooses another bound, and
`decode_fields_at_depth` gates recursive decoding of nested messages
at a depth of 100) turns a whole message into a generic `Vec<Field>` and
`encode_fields` turns it back, so fields your schema does not know about
survive a decode/encode round trip semantically and in order
(byte for byte for canonical input; padded varints/tags/lengths are
re-encoded canonically, group bodies verbatim). For singular fields
use `last_varint_checked`, `last_string_checked`,
`last_bytes_checked`, `last_fixed32_checked`, and
`last_fixed64_checked`: protobuf singular semantics are last-wins,
and the same field number arriving with another wire type is an
error. The older `first_*` helpers remain as lookup conveniences
only -- they are not singular-field semantics.

Proto2 groups (wire types 3 and 4) are deprecated: the typed `Reader`
rejects them, but `decode_fields` preserves an unknown group verbatim
as `Field.Group` (inner structure validated, nesting depth-capped,
inner tags counted toward the field cap), so forwarding a message
never silently drops one. Group nesting spends from the same depth
budget as embedded messages (`decode_fields_at_depth`): alternating
the two cannot multiply the limit, and `encode_fields_checked`
counts the outer group itself, so it never emits a message
`decode_fields` would refuse -- nor refuses a large preserved group
body over the per-message field cap. Field numbers in the
protobuf-reserved range 19000..19999 are rejected on decode exactly
as on encode, and `encode_fields_checked` validates hand-constructed
fields (field number, fixed32 range, group body) before anything
reaches the wire; plain `encode_fields` remains for fields that came
from `decode_fields`.

## Schema parsing

`parse_proto` reads the subset real schemas use day to day:

- `syntax`, `package`, `import` (including `public` and `weak`), and
  options at file, message, enum, service, method, and field level
  (custom option values are kept as raw text)
- messages with nested messages and enums, every scalar type,
  message/enum-typed fields, `optional`/`repeated`/`required` labels
- `map<key, value>` fields, `oneof` blocks, `reserved` ranges and names
- enums with negative values and `allow_alias`
- services whose rpc methods stream in either direction, with method
  option blocks
- `//` and `/* */` comments, string escapes, adjacent string literals

Helpers on top of the AST: `message_named`, `enum_named`,
`service_named`, `field_by_number`, `field_by_name`, `is_scalar_type`,
`scalar_wire_type`, `effective_packed` (explicit `[packed = ...]` wins,
otherwise the proto3 default applies), `field_json_name`,
`method_kind`, and `dispatch_table`, which yields
`(method_path, request_type, response_type, kind)` for every rpc.

`validate_proto` runs the structural checks that need no imports:
duplicate field numbers, names, and JSON names; invalid or reserved
field numbers and names; invalid map key types; `required` under proto3;
proto3 enums whose first value is not zero; duplicate enum values
without `allow_alias`; duplicate top-level and method names. Imports are
recorded, never fetched, so resolving types across files is the caller's
step. Proto2 `extend` blocks are skipped (the block alone, never the
declaration after it) so the rest of a schema still parses; groups
are an error. Untrusted schemas are bounded before allocation:
`parse_proto` refuses sources over `MAX_PROTO_SOURCE_BYTES` (4 MiB)
or `MAX_PROTO_TOKENS` (262,144) tokens, nested messages, skipped
blocks, and aggregate option values share a nesting ceiling of 100,
and `parse_proto_with_limits` raises the bounds explicitly.
Integer literals follow protoc (`010` is octal 8, `08` and a bare
`0x` are errors, `-9223372036854775808` is representable), field
numbers 0 / 19000..19999 / above 536870911 are refused at parse
time, and string escapes above one byte (`\400`) are errors rather
than being masked or dropped.

## gRPC layer

- **Frames.** `encode_frame_checked` / `decode_frame` handle the 5-byte
  prefix (compression flag plus big-endian length); the unchecked
  `encode_frame` remains only for already-bounded payloads.
  `decode_frames` walks a whole buffer, bounded by frame count and
  total payload as well as per-message size (`decode_frames_bounded`
  chooses the bounds); `FrameDecoder` is incremental, for stream
  chunks that split a frame anywhere, and its `push` returns an error
  instead of buffering past a cap (16 MiB by default,
  `FrameDecoder.with_limits`). A 4 MiB default message limit matches
  the reference implementations and is adjustable per call
  (`decode_frame_limit`, `encode_frame_checked`,
  `FrameDecoder.with_limit`). Reserved flag bits are rejected on the
  first byte alone; gRPC-Web's `0x80` trailer frame is a distinct
  API (`decode_grpc_web_frame` / `encode_grpc_web_trailer_frame_checked`,
  which refuse the undefined compressed-trailer flag `0x81`), never
  masked down to a data frame. `decode_grpc_web_frames` walks a whole
  gRPC-Web body (trailer frame last, exactly once), and
  `encode_grpc_web_text` / `decode_grpc_web_text` /
  `decode_grpc_web_text_frames` handle `application/grpc-web-text`:
  chunked base64 padding at flush boundaries is accepted, whitespace,
  line wrapping, and URL-safe alphabets are rejected rather than
  skipped, and the decoded size is capped per segment. Streaming
  forms exist for both gRPC-Web layers: `GrpcWebFrameDecoder`
  (trailer last and unique, enforced as frames arrive) and
  `GrpcWebTextDecoder` (text chunks may split a base64 quantum
  anywhere, including inside padding; at most 3 chars buffered,
  total decoded size capped, `finish()` flushes a final unpadded
  partial quantum). Every incremental decoder also carries an
  aggregate per-stream budget by default (16,384 messages / 64 MiB
  payload, the `StreamBudget` defaults): per-message caps alone let
  a peer send individually legal frames forever, so the bound is a
  default to raise explicitly (`with_budget`), not an opt-in to
  remember. All three decoders are linear types: they cannot be
  cloned (a pre-poison clone would resync after the original
  poisons) and are consumed with `finish()` -- Ok only on a clean
  end (drained, unpoisoned, and for gRPC-Web the trailer frame
  delivered; a whole-body `decode_grpc_web_frames` likewise refuses
  a body with no trailer) -- or `close()` to abandon.
- **Status.** All 17 codes with numbers and names both ways
  (`status_number`, `status_from_number`, `status_name`,
  `status_from_name`), `GrpcStatus`, trailer building and parsing
  (`status_trailers`, `parse_status`, `is_trailers_only`), and
  `grpc-message` percent-encoding exactly as the wire protocol defines
  it. A trailer block without `grpc-status` is an error, never a silent
  OK; a canonical numeric code this build does not know (a future
  code) maps to UNKNOWN with its message preserved, like reference
  clients (`status_from_number_or_unknown` is the same mapping for a
  bare number), while non-canonical spellings stay errors.
  `grpc-status-details-bin`, when present, must be the single
  canonical spelling carrying strict base64 within the value cap;
  a plain/variant/duplicate/garbage details pair is refused.
  `http_status_to_grpc_status` applies the gRPC HTTP-to-status table
  (400 INTERNAL, 401 UNAUTHENTICATED, 403 PERMISSION_DENIED, 404
  UNIMPLEMENTED, 429/502/503/504 UNAVAILABLE, else UNKNOWN) to
  responses that carry no trailers, and `grpc_status_to_http_status`
  is the google.rpc reverse table for serving a status over plain
  HTTP (deliberately not the inverse: several codes share a 400).
  `status_trailers_checked` refuses a message its own parser would
  refuse (NUL, oversize once percent-encoded) instead of truncating
  it, and leading/trailing spaces in a message are percent-encoded
  so a trimming hop cannot eat them -- and a literal edge space on
  decode is refused, so `parse_status` and `validate_metadata_pairs`
  cannot disagree about the same trailer. Invalid percent escapes
  (truncated, non-hex) and percent-decoded bytes that are not valid
  UTF-8 (overlong, surrogate, truncated sequences) are errors;
  decoding happens exactly once. Trailer frame payloads go
  through `parse_grpc_web_trailer_payload` / `parse_grpc_web_status`
  (CRLF only, no blank lines, folding, or duplicate `grpc-status`)
  and are emitted by `encode_grpc_web_trailer_payload` /
  `encode_grpc_web_status_trailer_frame` under the same rules,
  including the status semantics (known canonical code, cleanly
  decodable message); the encoder also refuses transport-owned,
  other reserved `grpc-*`, and credential keys in a trailer frame
  (only `grpc-status`, `grpc-message`, and ordinary custom trailers
  may be emitted), so this side cannot manufacture a trailer a
  gateway would merge into HTTP framing/identity headers.
- **Metadata.** Key validation (lowercase letters, digits, `-`, `_`,
  `.`), `-bin` binary keys with strict base64 values (padded and
  unpadded input both accepted, padding only at the end, zero trailing
  bits), and the reserved `grpc-` prefix, which user metadata may not
  spoof -- including the family spellings a normalising hop can
  turn into the real key (`grpc_status`, `grpc.status`,
  `grpc-status-bin`, `authorization_bin`): sensitive families may
  only appear in canonical spelling (plus a single
  `authorization-bin`) and never twice across spellings, so plain
  plus `-bin` authorization is two credentials and is refused.
  `encode_metadata` rejects reserved keys, transport-owned keys
  (`content-type`, `host`, `te`, `cookie`, `set-cookie`,
  `proxy-authorization`, `connection`, `content-encoding`, the
  proxy-trust `forwarded` / `x-forwarded-*` / `x-real-ip` /
  method-override / original-url family, browser-owned `origin` /
  `referer`, auth challenges, the HTTP/2 pseudo-headers
  (`:method` / `:path` / `:scheme` / `:authority` / `:status`), the
  residual CDN client-ip / original-host spellings, `x-envoy-*`
  mesh-internal keys, response/security headers (`access-control-*`,
  `location`, `content-security-policy`, ...), and the other
  `is_transport_metadata_key` headers -- user metadata carrying them
  is header smuggling, e.g. a spoofed client IP for a downstream
  authz check), control bytes (CR/LF header injection), and
  oversize keys/values; `validate_metadata_pairs` gates a whole
  inbound block (pair, value, and total caps; duplicate sensitive
  keys -- `authorization`, the API-key credential headers
  (`x-api-key`, `api-key`, `x-auth-token`, which stay legal once as
  user metadata), `cookie`, `proxy-authorization`,
  `content-type`/`te`/`host`, every other transport key, and any
  `grpc-*`, including `-bin` spellings -- refused rather than
  first-wins), and `validate_user_metadata` additionally refuses
  reserved and transport-owned keys outright. Error messages never
  echo a subject/scope/method, and every other echo of caller/peer
  input is capped at `MAX_ERROR_ECHO_BYTES` (64) and sanitised, so a
  100 kB key or schema token cannot amplify into logs and a newline cannot inject a
  log line. ASCII values are 0x20..0x7E only
  (non-ASCII belongs in `-bin`) with no leading/trailing space
  (HTTP hops trim optional whitespace, so edge spaces are a
  reader differential), and
  `encode_metadata` caps raw `-bin` values so their base64 form always
  fits the wire value cap. Key classification
  (`is_reserved_metadata_key`, `is_binary_metadata_key`) is
  case-insensitive so a case-preserved hop cannot spoof `Grpc-Status`
  or `AUTH-BIN` past a filter, while the wire form itself must stay
  canonical lowercase.
- **Headers.** `method_path_checked` / `parse_method_path` validate
  every segment as a proto identifier, so spaces, `%2F`, `..`, and
  empty segments cannot reach a transport that normalises differently;
  `is_grpc_content_type` / `is_grpc_web_content_type` are exact
  allowlists (`+proto`, `+json`, gRPC-Web text variants), not prefixes,
  and never trim edge whitespace into acceptance;
  `check_content_type_from_metadata` / `check_te_from_metadata` gate
  the inbound block directly (exactly one canonical content-type for
  the native or web allowlist; `te` absent or exactly one `trailers`),
  refusing duplicates and variant spellings instead of first-wins.
  Trace context (`traceparent`, `tracestate`, `x-b3-*`,
  `x-amzn-trace-id`) may propagate once as user metadata, but
  duplicates are two trace identities and are refused.
- **Deadlines.** `grpc-timeout` encode/decode across all six units in
  strict canonical form, plus a `Deadline` type on the caller's
  monotonic microsecond clock: `Deadline.from_header` clamps a
  client-supplied timeout to a server cap (one day by default),
  `remaining_micros` / `expired` / `check` enforce it, and
  `propagate` / `timeout_header` carry the smaller budget downstream
  (`propagate_checked` refuses an expired parent, a zero budget, or
  remaining below a caller-set minimum usable budget before the
  downstream call is dispatched),
  `Deadline.from_metadata` refuses duplicate `grpc-timeout` values
  instead of first-wins, and a one-way `CancelToken` plus
  `check_call_active` gate cancellation next to the deadline. The
  expiry instant is private, so a `Deadline` cannot be hand-built
  past the clamps. Timeout arithmetic saturates instead of wrapping,
  and `decode_timeout_nanos_capped` / `encode_timeout_nanos` keep
  sub-microsecond values exact. Fresh-timeout encoding rounds up
  through coarser units instead of jumping to the `99999999H` wire
  maximum, while propagation encoding (`timeout_header`,
  `encode_timeout_micros_floor`) rounds down, so a downstream hop
  never receives a later deadline than the parent holds.
- **Auth and compression gates.** `bearer_token` (exactly one
  authorization value, RFC 6750 b64token charset, no second
  credential in `-bin`/underscore spelling), `authorize_method`
  (UNAUTHENTICATED without a principal or with an empty subject,
  PERMISSION_DENIED without the method's scope, an empty required
  scope fails closed -- any-authenticated access is the explicit
  `authorize_method_any_authenticated` opt-in (or the
  `allow_any_authenticated` flag on `authorize_method_options`), so a
  forgotten scope never opens a method -- non-canonical or
  percent-encoded method paths denied even when a scope matches
  them verbatim, wildcard scopes grant nothing, and server
  reflection and channelz -- `is_reflection_method` /
  `is_channelz_method` -- always require an explicit scope and are
  never any-authenticated),
  `check_frame_compression` (compressed frames only for a negotiated
  `grpc-encoding`; `check_frame_compression_from_metadata` refuses
  duplicate or variant-spelled `grpc-encoding` instead of resolving
  it first-wins), `check_decompressed_size` plus the cumulative
  `DecompressionCap` (fed chunk by chunk as a decoder produces
  output, poisoning past the cap, so a zip bomb is stopped before it
  is allocated; the ratio bound is the default, not an opt-in --
  `DecompressionCap.default(compressed_bytes)` and
  `DecompressionCap.for_frame` (which binds the ratio to the frame's
  own payload length) apply 100:1 so a tiny frame cannot expand to
  the full message cap, and the ratio-less form is spelled
  `absolute_only` so choosing it is visible) and the per-call
  `StreamBudget`
  (message count and total payload across a whole stream), and
  `require_tls` (plaintext only to an exact loopback host). Both
  budgets, `CancelToken`, and the frame/text decoders are linear types:
  cloning one does not compile, sharing is by `split()` (which
  carves the child's allowance out of the parent's, conserving the
  total), and each is consumed with `close()`.
  `StreamBudget.accept_decompressed` charges the aggregate budget
  the decompressed size with the ratio checked against the frame's
  own payload, so individually ratio-legal compressed frames
  cannot expand past the stream budget in aggregate.
- **Retry and flow-control gates.** `RetryBudget` is the client
  ceiling against retry amplification: at most 5 attempts total
  (3 by default, first attempt included), idempotent methods and
  retryable statuses only (`is_retryable_status`: UNAVAILABLE,
  ABORTED), exponential backoff with a floor and cap, and no retry
  whose wait does not fit inside the call deadline; refusals
  poison the budget. `authorize_retry_seeded` adds deterministic
  seeded jitter (`retry_jitter_micros`, splitmix64 mix of seed and
  attempt, in [0, backoff)) on top of the backoff -- seed per logical
  call so clients decorrelate, a fixed seed only for tests/replays --
  and the deadline-fit check charges backoff + jitter. `FlowControlWindow` is the accounting gate
  for HTTP/2 flow control (initial 65535, maximum 2^31-1): charge
  inbound DATA with `consume`/`consume_frame` before buffering it,
  `replenish` only for bytes the handler has actually consumed,
  and `split` a stream window out of the connection window so
  streams cannot collectively outrun it; `split_fair(shares)` caps
  the carve at one fair share of the remaining streams (100 bytes
  over 3 streams splits 33/33/34) so the first stream cannot starve
  the rest, and refuses to mint a zero-credit stream when the window
  cannot give every remaining share a byte. Both are linear.
- **Well-known shapes.** `encode_timestamp` / `decode_timestamp` and
  `encode_duration` / `decode_duration` for the
  `{ int64 seconds = 1; int32 nanos = 2; }` layout, with spec range
  and sign checks, wrong-wire-type rejection, protobuf last-wins
  duplicates, and `encode_timestamp_checked` /
  `encode_duration_checked` for unvalidated values.

## Transport scope

The package covers the message layer (`grpc.blood`) and the HTTP/2
byte layer (`http2.blood`): client connection preface, SETTINGS
(including ACK and initial-window deltas), HEADERS with CONTINUATION
reassembly under byte/frame caps, HPACK encoding and decoding with
the dynamic table and Huffman strings, DATA under connection and
stream flow-control windows, WINDOW_UPDATE, PING, GOAWAY, and
RST_STREAM, with a per-stream state machine and fail-closed framing
errors (wrong stream parity or reuse, oversized frames, pseudo-header
violations, connection-specific fields, CONTINUATION floods, DATA
past the window). A framing error poisons the connection: the caller
sends GOAWAY with `last_error_code()` and closes. Server push is
refused (`SETTINGS_ENABLE_PUSH` 0, `PUSH_PROMISE` is a connection
error), and streams past `SETTINGS_MAX_CONCURRENT_STREAMS` are refused
with `RST_STREAM`/`REFUSED_STREAM` after their header block is decoded
so HPACK state stays in sync.

What it does not do: open sockets, or TLS/ALPN negotiation. The
package declares `caps: []`; the caller owns the TCP/TLS stream (h2c
prior-knowledge, or TLS with ALPN `h2` from the caller TLS stack) and
pumps bytes: `initial_bytes()` first, then `receive()` for inbound
bytes (draining `take_pending()` for generated SETTINGS/PING ACKs),
and `send_headers()` / `send_data()` / `send_grpc_message()` /
`replenish_recv()` for outbound bytes. Payload compression (gzip and
friends, negotiated through `grpc-encoding`) is likewise the caller
step; the frame compression flag is carried faithfully. There is no
code generator: the schema AST and dispatch table are the surface a
generator or a hand-written dispatcher builds on.

That boundary comes with a normative integration contract, because a
naive integration is an open service. Before dispatch, the caller
must: validate the inbound metadata block (`validate_metadata_pairs`);
authenticate (`bearer_token`, then caller-side token verification) and
authorize per method (`authorize_method` with an explicit scope;
`authorize_method_any_authenticated` only where any authenticated
caller is intended); build the deadline with
`Deadline.from_header` under a server cap and `Deadline.check` it
before the handler and between stream items; accept compressed frames
only for a negotiated encoding (`check_frame_compression_from_metadata`), cap the
decompressed size at the message limit chunk by chunk with the
ratio bound (`DecompressionCap.default` / `for_frame`, not only the
post-hoc `check_decompressed_size`), bound the whole stream (the
frame decoders built-in aggregate budget, or `StreamBudget` for a
hand-rolled loop, charging decompressed sizes); replenish receive
credit with `replenish_recv` only after the handler consumes DATA;
budget client retries with `RetryBudget` (idempotent methods only);
do not register server reflection or channelz in production, or gate
them behind an admin scope; and require TLS for every non-loopback
peer (`require_tls`).

## Development

```bash
blood check
blood test    # 135 tests, protobuf + RFC 7541 Appendix C vectors
cd examples && blood run     # example program
```

Requires Blood 0.0.29+. Blood is pre-alpha; APIs may change with the
language.

## License

MIT.
