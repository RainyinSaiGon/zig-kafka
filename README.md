# zig-kafka

A small Zig exercise in TCP networking. It was meant to grow into a distributed message queue, but stopped at the first step. **It is no longer worked on.**

## What it does

The server accepts one client on `127.0.0.1:1234`, reads one message, sends it back and exits. A message is one length byte followed by the text, so it can be at most 255 bytes long. Networking goes through Zig's `std.Io`.

There are no topics, consumer groups, storage or replication.

## Run it

Needs Zig 0.16.0.

```bash
zig build
./zig-out/bin/zig_kafka server    # first terminal
./zig-out/bin/zig_kafka client    # second terminal: type a line and press Enter
```
