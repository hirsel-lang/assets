# FastCDC benchmark

Build from the repository root and run both modes on the same idle core.
Replace 21 with the logical CPU number on your host.

```sh
hirsel build bench --release -o /tmp/asset-chunks
for rounds in 0 256 256 256 256 256; do
    for mode in batch stream; do
        taskset -c 21 perf stat -e instructions:u /tmp/asset-chunks "$mode" "$rounds"
    done
done
```

Each pass splits 4 MiB of little-endian u64 draws from `std.rand.new(1, 2)`
with 2, 8 and 32 KiB sizes. Streaming feeds 64 KiB at a time. Both modes
materialize ranges and sum `offset ^ length` for every chunk. One pass yields
417 chunks and a checksum of 883332592. The timer excludes data generation
and printing. Divide bytes × 1000 by nanoseconds for decimal MB/s.
Subtract the zero-round instruction count for the same mode before dividing
by the measured bytes. The measurement excludes pack construction and SHA-256.

On an AMD EPYC 7401P, five interleaved runs per mode, 1 GiB per run, used
the same logical CPU. The Rust comparison used fastcdc 5.0.0
`v2020::FastCDC::new` compiled with `rustc 1.99.1 -O`. It collected the same
offset and length pairs into a vector and produced the same checksum.

| Implementation | Median MB/s | Range in MB/s | Median user instructions/byte |
|---|---:|---:|---:|
| Hirsel one-shot | 1488.58 | 832–1600 | 7.1887 |
| Hirsel stream | 1455.99 | 1326–1551 | 7.1912 |
| Rust one-shot | 1932.74 | 1895–2007 | 6.7807 |

This was a shared host. The slowest one-shot run took 1.29 seconds, with
the same instruction count per byte to four decimals as the other runs.
