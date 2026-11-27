## Fleet notes for this tree

Building only `polkadot` and `node-cli`, full workspace does not fit a 16 GB box.

- `--profile release` already tuned, do not add LTO swaps
- wasm target required once, `rustup target add wasm32-unknown-unknown`
- keep `CARGO_INCREMENTAL=1` for patch-level rebuilds
