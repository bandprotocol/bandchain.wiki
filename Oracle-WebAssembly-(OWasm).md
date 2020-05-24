
Oracle WebAssembly, or Owasm for short, is Band Protocol's  Domain Specific Language (DSL) for writing oracle scripts [oracle scripts](./Terminology#oracle-scripts) to be used in the BandChain ecosystem.

## Owasm Library Structure

The Owasm library consists of two primary modules: `owasm/oei` and `owasm/ext`.

### `Owasm/OEI`

The OEI modules defines a set of functions that are part of the Owasm Oracle Environment Interface. These functions are then accessible to an oracle script during its execution.

#### `OEI` Module Functions

##### `getAskCount() -> i64`

Gets the number of validators that the current data request specifies.

Returns:

- `askCount: i64` - The requested validator count.

##### `getMinCount() -> i64`

Gets the number of validators that is enough to push this data request into the aggregation phase.

Returns:

- `minCount: i64` - The sufficient validator count.

##### `getAnsCount() -> i64`

Gets the number of validators among the requested ones that replied with raw data reports. Return zero during the _preparation_ phase.

Returns:

- `ansCount: i64` - The received validator count.

##### `getPrepareBlockTime() -> i64`

Gets the time at which the _preparation_ phase of this data request was being run.

Returns:

- `timestamp: i64` - The block timestamp during the preparation phase.

##### `getAggregateBlockTime() -> i64`

Gets the time at which the _aggregation_ phase of this data request was being run. Return zero during the _preparation_ phase.

Returns:

- `timestamp: i64` - The block timestamp during the aggregation phase.

##### `pub fn readValidatorAddress(validatorIndex: i64, resultOffset: *mut u8) -> i64`

Reads the address of a validator at the given index.

Parameters:

- `validatorIndex: i64` - The validator index. Must be nonnegative and not greater than the number of requested validators.
- `resultOffset: i32ptr` - The memory offset to save the validator's address

##### `getCallDataSize() -> i32`

Gets the size of calldata set by the current function's caller in bytes. For the outermost function call, the data is always the data request's encoded parameters.

Returns:

- `dataSize: i32`: - The size of the calldata in bytes.

##### `readCallData(i32ptr, i32, i32) -> ()`

Reads the specific part of calldata into the runtime memory. The function will fail if `seekOffset + resultSize > getCallDataSize()`.

Parameters:

- `resultOffset: i32ptr` - The starting memory offset to copy calldata into.
- `seekOffset: i32` - The starting offset of calldata to start copying.
- `resultSize: i32` - The number of bytes to copy.

##### `saveReturnData(i32ptr, i32, i32) -> ()`

Saves the specific part of memory as the return data of the current Owasm execution.

Parameters:

- `dateOffset: i32ptr` - The starting memory offset to copy return data into.
- `dataSize: i32` - The number of bytes to copy.

##### `requestExternalData(i64, i64, i32ptr, i32)`

[sec:owasm-request-external-data]: #requestExternalDatai64-i64-i32ptr-i32

Issues a raw data request for a specific data source to block validators. The function can only be called during the preparation phase of an oracle script.

Parameters:

- `dataSourceId: i64` - The unique identifier of the data source to request data.
- `externalDataId: i64` - The unique identifer for this raw data request.
- `dataOffset: i32ptr` - The starting memory offset of the parameter to data source.
- `dataLength: i32` - The size of the parameter in bytes.

##### `getExternalDataSize(i64, i32) -> i32`

Gets the size of raw data report for a specific raw data request from a specific block validator. Return `-1` if the validator did not report data.

Parameters:

- `externalDataId: i64` - The unique identifier of the raw data request.
- `validatorIndex: i32` - The index of block validators. 0 for the first, 1 for the second validator, and so on. Must be less than the number of requested validators.

##### `readExternalData(i64, i32, i32ptr, i32, i32) -> ()`

Reads the specific part of raw data reports into the runtime memory. The function will fail if `seekOffset + resultSize > getExternalDataSize()`.

Parameters:

- `externalDataId: i64` - The unique identifier of the raw data request.
- `validatorIndex: i32` - The index of block validators. 0 for the first, 1 for the second validator, and so on. Must be less than the number of requested validators.
- `resultOffset: i32ptr` - The starting memory offset to copy raw report data into.
- `seekOffset: i32` - The starting offset of raw report data to start copying.
- `resultSize: i32` - The

### `Owasm/Ext`

The Owasm extension module provides a convenient way to write oracle scripts that connect to various public APIs. Examples of these are functions to calculate the mean, median, and majority values from the validator's reported results, which can be used during the aggregation phase of an oracle script,

#### `Ext` Module Functions

TBD
