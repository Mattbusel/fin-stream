# fin-stream: A price is not a float.

English | [简体中文](README.zh-CN.md) | [日本語](README.ja.md) | [한국어](README.ko.md)

[![crates.io](https://img.shields.io/crates/v/fin-stream.svg)](https://crates.io/crates/fin-stream)
[![docs.rs](https://docs.rs/fin-stream/badge.svg)](https://docs.rs/fin-stream)
[![MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

**Round the price at the edge *and every decision downstream is a guess.*** Every exchange sends the same trade in a different shape, and most bots land the price in a float on the first line, where 0.1 + 0.2 is 0.30000000000000004. fin-stream turns seven venues' messages into one exact-decimal tick, so the price your strategy sees is the price the exchange sent.

| **7** | **~1.2B** | **0** | **343** |
|---|---|---|---|
| [venues into one tick type](https://github.com/Mattbusel/fin-stream) | [ring-buffer push/pops a second on one thread](https://github.com/Mattbusel/fin-stream) | [panics on malformed input: every bad field is a typed error](https://github.com/Mattbusel/fin-stream) | [crates.io downloads](https://crates.io/crates/fin-stream) |

```sh
cargo add fin-stream serde_json
```

Binance · Coinbase · Kraken · OKX · Bybit · Alpaca · Polygon · market-maker-rs users get it via [market-maker-fin-stream](https://crates.io/crates/market-maker-fin-stream)

**Already done.**

- **Seven venues, one shape.** Strings from Binance and Coinbase, JSON numbers from Alpaca and Polygon: one Decimal tick out.
- **About 1.2 billion ring-buffer ops a second.** Exactness without giving up the hot path.
- **It says whose clock it is.** Every tick records whether its timestamp is the exchange's or your machine's.
- **No silent zeros.** A missing field, a malformed price or a zero-size print is a typed StreamError, never a panic.

**Where this goes.**

- **Exact from wire to fill.** Built so a strategy, its backtest and its recorder read the same number to the last digit.
- **The normalized feed every Rust trading system shares.** Where this goes: one tick type across venues, asset classes and research.

Project site: https://mattbusel.github.io/fin-stream/

## Install

```bash
cargo add fin-stream serde_json
```

## Use

```rust
use fin_stream::tick::{Exchange, RawTick, TickNormalizer};
use serde_json::json;

fn main() -> Result<(), fin_stream::StreamError> {
    let normalizer = TickNormalizer::new();

    // One BTC trade each, in the JSON shape each exchange really sends.
    let trades = [
        (Exchange::Binance, json!({"p": "64251.30", "q": "0.40", "m": true, "t": 7, "T": 1790260201205u64})),
        (Exchange::Coinbase, json!({"price": "64250.10", "size": "0.012", "side": "buy"})),
        (Exchange::Alpaca, json!({"p": 64252.0, "s": 0.05, "i": 99})),
        (Exchange::Polygon, json!({"p": 64249.75, "s": 0.2, "i": "p-1"})),
    ];

    // Four formats in, one tick type out.
    for (venue, payload) in trades {
        let tick = normalizer.normalize(RawTick::new(venue, "BTC-USD", payload))?;
        let side = tick.side.map_or("n/a".to_string(), |s| s.to_string());
        println!("{:<9} {:<5} {:>6} BTC @ {}", tick.exchange.to_string(), side, tick.quantity, tick.price);
    }

    // Bad input is a typed error, not a panic.
    let broken = RawTick::new(Exchange::Binance, "BTC-USD", json!({"q": "1"}));
    println!("no price  -> {}", normalizer.normalize(broken).unwrap_err());
    Ok(())
}
```

[Docs](https://docs.rs/fin-stream) · [crates.io](https://crates.io/crates/fin-stream) · [Site](https://fin-stream-rs.vercel.app/)

More: [docs/DETAILS.md](docs/DETAILS.md)

MIT license. Does not place orders. Not financial advice.