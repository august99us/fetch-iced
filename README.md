# fetch-iced

GUI for Fetch built with [iced-rs](https://github.com/iced-rs/iced).

## Building

This package depends on `fetch-core` and `fetch-common` from the main [fetch](https://github.com/august99us/fetch) repository.

Clone both repositories side by side:

```bash
git clone https://github.com/august99us/fetch.git
git clone https://github.com/august99us/fetch-iced.git
cd fetch-iced
cargo build --release
```

## Running

```bash
cargo run --release
```
