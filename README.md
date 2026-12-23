# uuix

A tiny, fast, cryptographically secure UUID v4 generator for Blood.

> Port of [krthr/uuix](https://github.com/krthr/uuix) (the Crystal port of [@lukeed/uuid](https://github.com/lukeed/uuid)).

## How it works

Like `krthr/uuix` and `@lukeed/uuid`, performance comes from two ideas:

1. **Precomputed hex-pair lookup table** (`HEX_PAIRS`, 512 bytes in `.rodata`) emitting two hex characters per byte instead of formatting one nibble at a time.
2. **Buffered entropy pool** (`BUFFER_SIZE = 4096` bytes by default), requesting 4096 bytes from `std.sys.Random` up front and slicing off 16-byte chunks for **256** UUIDs before refilling.

All generated UUIDs conform to RFC 9562 §5.4 / RFC 4122 v4 (`version = 4`, `variant = 1`).

## Installation

```sh
blood pkg add github:krthr/uuix-blood@v0.2.0 --name uuix --caps Random
blood pkg lock
```

Or add it to your `package.blood`:

```blood
deps: [
    Dep {
        name: "uuix"
        source: .Git { url: "https://github.com/krthr/uuix-blood.git", tag: "v0.2.0" }
        caps: [.Random]
    }
]
```

## Usage

### Direct `Generator` (fastest, no locking)

```blood
let gen = uuix.Generator.new()
let id = gen.random()? // e.g. "bc524cd7-5ec3-48c4-9bcc-e9013c69dd6e"
```

Write directly into a caller-provided buffer with zero heap allocations on the buffered fast path:

```blood
let out: [u8; 36] = [0u8; 36]
gen.write_into(mut out)?
```

Configure a custom refill pool size (at least 16 bytes):

```blood
let gen = uuix.Generator.with_buffer_size(8192)
```

### Ambient `Pool` service (thread-safe, no explicit state threading)

```blood
provide { uuix.Pool.Buffered } {
    let id = uuix.random()?
    let raw = uuix.random_bytes()?
}
```

### Pure formatting helpers

```blood
let id = uuix.format(raw_16_bytes)
uuix.format_into(raw_16_bytes, mut out_36_bytes)
```

## Benchmarks

Run micro-benchmarks (`blood bench`) and the live OS entropy benchmark (`blood run --release uuix.benchmark.main`):

```sh
blood test
blood bench
blood run --release uuix.benchmark.main
```

Measured with `blood 0.0.19` (`-O3`, macOS arm64, 1,000,000 iterations with `std.sys.Random.Live`):

| Benchmark | Time | Throughput | Allocs/op | Bytes/op |
|---|---:|---:|---:|---:|
| `uuix.Generator.write_into` | 55.2 ns/op | 18.1M ops/s | 0.00 | 16 B/op |
| `uuix.Generator.random` | 66.8 ns/op | 15.0M ops/s | 1.00 | 80 B/op |
| `uuix.random` (`Pool.Buffered`) | 75.4 ns/op | 13.3M ops/s | 1.00 | 80 B/op |
| `std.Uuid.v4().text()` | 735.1 ns/op | 1.36M ops/s | 2.00 | 96 B/op |

`uuix.Generator.random` is ~11x faster than `std.Uuid.v4().text()` on live OS entropy.

## License

MIT
