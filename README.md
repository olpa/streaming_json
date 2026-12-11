# Streaming JSON

Parse and transform JSON through a sliding window, without waiting for the complete document to load.

![Screencast from `ddb_convert` example](./examples/dynamodb/screencast/ddb_convert_screencast.gif)

## Contents

- [`RJiter`](./rjiter/): streaming JSON parser for Rust
- [`scan_json`](./scan_json/): do actions while parsing JSON
- [`u8pool`](./u8pool/): pre-allocated stack for u8 slices
- [`examples`](./examples/)
- [`benchmarks`](./benchmarks/)

## Benchmark based on DynamoDB JSON format conversion

`scan_json` is the fastest, 12 times faster than the Python boto version.

![](./benchmarks/dynamodb/transcript/performance_comparison.png)

## ⚠️ Soundness notice

The crates `rjiter` and `u8pool` currently contain code with known soundness issues, and `scan_json` depends on them. In certain scenarios, undefined behavior may be possible through safe public APIs, potentially resulting in unexpected behavior or memory safety problems.

See [issue #146](https://github.com/olpa/streaming_json/issues/146) for details. Users, particularly those considering production or security sensitive applications, should review the reported issues and assess whether the associated risks are acceptable for their use case.
