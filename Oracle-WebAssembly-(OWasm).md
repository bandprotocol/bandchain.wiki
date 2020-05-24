Oracle WebAssembly, or Owasm for short, is the standard for writing and compiling [oracle scripts](https://github.com/bandprotocol/bandchain/wiki/Terminology#oracle-scripts) in the BandChain ecosystem. The library can be used to compile

## Owasm Library Structure

The Owasm library consists of two primary modules: `owasm/core` and `owasm/ext`.

### `Owasm/Core`

The backbone of the [Owasm crate](https://docs.rs/owasm/0.1.7/owasm/). It defines the methods used to encode and decodes input commands as well as the output data. The custom `oracle` trait implemented also allows arbitrary data types to be converted from/to external data.

### `Owasm/Ext`

The extension library provides a convenient way to write oracle scripts that connect to various public APIs. Examples of these are functions to calculate the mean, median, and majority values from the validator's reported results, which can be used during the aggregation phase of an oracle script.

### `Owasm/OEI`

The Owasm Execution Interface module aims to help in defining the execution steps of an oracle script. It provides helper functions for interacting with the incoming [`MsgRequestData`](https://github.com/bandprotocol/bandchain/wiki/Protocol-Messages#msgrequestdata) parameters and the subsequent reports produced by the validators, amongst other things. Examples of these includes

- getting the ID of the current request
- getting the min and ask [counts](https://github.com/bandprotocol/bandchain/wiki/Protocol-Messages#msgrequestdata) of the request
- getting the block times when the prepare and aggregate phases of the oracle script was run
- getting the result of a [data source](https://github.com/bandprotocol/bandchain/wiki/Protocol-Messages#msgrequestdata) from a validator's [report](https://github.com/bandprotocol/bandchain/wiki/Protocol-Messages#msgrequestdata)

## Example Usage

The code below, written in Rust, shows an example usage of the Owasm library.

```rust
use borsh::{BorshDeserialize, BorshSchema, BorshSerialize};
use owasm::{execute_entry_point, ext, oei, prepare_entry_point};

#[derive(BorshDeserialize, BorshSchema)]
struct Input {
    symbol: String,
    multiplier: u64,
}

#[derive(BorshSerialize, BorshSchema)]
struct Output {
    px: u64,
}

#[no_mangle]
fn prepare_impl(input: Input) {
    // Yahoo price data source
    oei::request_external_data(14, 1, &input.symbol.as_bytes());
}

#[no_mangle]
fn execute_impl(input: Input) -> Output {
    let avg: f64 = ext::load_average(1);
    Output { px: (avg * input.multiplier as f64) as u64 }
}

prepare_entry_point!(prepare_impl);
execute_entry_point!(execute_impl);
```