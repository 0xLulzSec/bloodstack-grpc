# Example

`main.blood` at the package root is the example program. It parses a
small schema, prints the dispatch table, encodes an `Order` message,
wraps it in a gRPC frame, decodes it back, and prints the status
trailers that finish the call:

```blood
namespace bloodstack_grpc

pub fn main() needs { std.sys.Stdio } fails { std.sys.IoError } {
    // Order { id: "o-1", total_cents: 150, tags: ["new", "gift"] }
    let w = Writer.new()
    w.field_string(1, "o-1")
    w.field_int64(2, 150)
    w.field_string(3, "new")
    w.field_string(3, "gift")
    let frame = match encode_frame_checked(w.bytes(), false, DEFAULT_MAX_MESSAGE_BYTES) {
        .Ok(f) => f.clone(),
        .Err(m) => {
            std.sys.Stdio.write_out("frame error: ${m}\n")?
            return
        },
    }
    std.sys.Stdio.write_out("frame: ${to_hex(frame)}\n")?
    // frame: 00000000130a036f2d311096011a036e65771a0467696674
}
```

Run the full program with `blood run` from the package root:

```
package shop.v1, 2 messages, 0 schema problems
/shop.v1.Orders/GetOrder  GetOrderRequest -> Order  (unary)
/shop.v1.Orders/WatchOrders  GetOrderRequest -> Order  (server_streaming)
frame: 00000000130a036f2d311096011a036e65771a0467696674
decoded order o-1, total_cents=150, 4 fields on the wire
trailer grpc-status: 0
```
