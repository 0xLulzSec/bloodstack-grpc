# bloodstack-grpc

Protocol Buffers wire format, `.proto` schema parsing, and gRPC message
framing in **pure Blood Lang**. No FFI, no dependencies: one Blood package
that encodes and decodes the bytes gRPC actually puts on the wire, reads
the schema those bytes came from, and builds the status trailers that
finish every call.

## What is in the package

| File | Contents |
|---|---|
| `wire.blood` | Protobuf wire codec: varint, zigzag, fixed32/64, float/double, length-delimited fields, packed repeated fields, a strict `Reader`, and a generic field list that preserves unknown fields |
| `proto.blood` | `.proto` parser (messages, enums, services, maps, oneofs, reserved ranges, options, streaming rpc) plus schema validation and a dispatch table |
| `grpc.blood` | Length-prefixed message frames, an incremental frame decoder, all 17 status codes, trailers, metadata rules, `grpc-timeout` values, method paths, and Timestamp/Duration shapes |
| `main.blood` | Runnable example: parse a schema, encode a message, frame it, decode it back |
| `tests.blood` | 47 tests built on published encoding vectors, including negative hardening tests |

## Install

Vendor the package next to your app and declare both in a workspace.
In `workspace.blood` at the common root:

```blood
Workspace {
    members: ["app", "bloodstack-grpc"]
    toolchain: "0.0.28"
}
```

In the app's `package.blood`:

```blood
Package {
    name: "app"
    version: "0.1.0"
    entry: "app.main"
    caps: [.Stdio]
    deps: [Dep { name: "bloodstack_grpc", caps: [.Stdio] }]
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
                let total = match bloodstack_grpc.first_varint(fields, 2) {
                    .Some(v) => bloodstack_grpc.as_int64(v),
                    .None => 0,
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
reference decoders.

`decode_fields` (capped at 10,000 fields per message by default;
`decode_fields_limit` chooses another bound, and
`decode_fields_at_depth` gates recursive decoding of nested messages
at a depth of 100) turns a whole message into a generic `Vec<Field>` and
`encode_fields` turns it back, so fields your schema does not know about
survive a decode/encode round trip byte for byte. `first_varint`,
`first_string`, `first_bytes`, `first_fixed32`, and `first_fixed64` pull
individual fields out of that list.

Proto2 groups (wire types 3 and 4) are rejected with a clear error: they
are deprecated and outside this package's scope.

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
step. Proto2 `extend` blocks are skipped so the rest of a schema still
parses; groups are an error.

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
  `FrameDecoder.with_limit`).
- **Status.** All 17 codes with numbers and names both ways
  (`status_number`, `status_from_number`, `status_name`,
  `status_from_name`), `GrpcStatus`, trailer building and parsing
  (`status_trailers`, `parse_status`, `is_trailers_only`), and
  `grpc-message` percent-encoding exactly as the wire protocol defines
  it. A trailer block without `grpc-status` is an error, never a silent
  OK.
- **Metadata.** Key validation (lowercase letters, digits, `-`, `_`,
  `.`), `-bin` binary keys with strict base64 values (padded and
  unpadded input both accepted, padding only at the end, zero trailing
  bits), and the reserved `grpc-` prefix, which user metadata may not
  spoof. `encode_metadata` rejects reserved keys, control bytes
  (CR/LF header injection), and oversize keys/values;
  `validate_metadata_pairs` gates a whole inbound block (pair, value,
  and total caps; duplicate `authorization`/`grpc-*` refused rather
  than first-wins), and `validate_user_metadata` additionally refuses
  reserved keys outright.
- **Headers.** `method_path_checked` / `parse_method_path` validate
  every segment as a proto identifier, so spaces, `%2F`, `..`, and
  empty segments cannot reach a transport that normalises differently;
  `is_grpc_content_type` / `is_grpc_web_content_type` are exact
  allowlists (`+proto`, `+json`, gRPC-Web text variants), not prefixes.
- **Deadlines.** `grpc-timeout` encode/decode across all six units in
  strict canonical form, plus a `Deadline` type on the caller's
  monotonic microsecond clock: `Deadline.from_header` clamps a
  client-supplied timeout to a server cap (one day by default),
  `remaining_micros` / `expired` / `check` enforce it, and
  `propagate` / `timeout_header` carry the smaller budget downstream.
  Timeout arithmetic saturates instead of wrapping, and
  `decode_timeout_nanos_capped` keeps sub-microsecond values exact.
- **Auth and compression gates.** `bearer_token` (exactly one
  authorization value), `authorize_method` (UNAUTHENTICATED without a
  principal, PERMISSION_DENIED without the method's scope),
  `check_frame_compression` (compressed frames only for a negotiated
  `grpc-encoding`), `check_decompressed_size`, and `require_tls`
  (plaintext only to an exact loopback host).
- **Well-known shapes.** `encode_timestamp` / `decode_timestamp` and
  `encode_duration` / `decode_duration` for the
  `{ int64 seconds = 1; int32 nanos = 2; }` layout, with range and sign
  checks.

## Transport scope

This package works at the message layer, and the boundary is deliberate.
It encodes and decodes the length-prefixed frames that travel inside
HTTP/2 DATA frames, and it builds and parses the header and trailer
values gRPC defines. It does not open sockets and does not implement
HTTP/2 itself: header compression (HPACK), stream multiplexing, flow
control, and TLS/ALPN negotiation belong to the transport you pair it
with, whether that is an HTTP/2 stack, an in-process channel, or a test
harness moving frames and header pairs. The compression flag in each
frame is carried faithfully; compressing or decompressing the payload
itself (gzip and friends, negotiated through `grpc-encoding` metadata)
is likewise the caller's step. There is no code generator: the schema
AST and dispatch table are the surface a generator or a hand-written
dispatcher builds on.

That boundary comes with a normative integration contract, because a
naive integration is an open service. Before dispatch, the caller
must: validate the inbound metadata block (`validate_metadata_pairs`);
authenticate (`bearer_token`, then caller-side token verification) and
authorize per method (`authorize_method`); build the deadline with
`Deadline.from_header` under a server cap and `Deadline.check` it
before the handler and between stream items; accept compressed frames
only for a negotiated encoding (`check_frame_compression`) and cap
the decompressed size at the message limit
(`check_decompressed_size`); and require TLS for every non-loopback
peer (`require_tls`).

## Development

```bash
blood check
blood test    # 47 tests, vectors from the protobuf encoding guide
cd examples && blood run     # example program
```

Requires Blood 0.0.28+. Blood is pre-alpha; APIs may change with the
language.

## License

MIT.
