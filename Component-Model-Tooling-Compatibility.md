# `0xc` - Component Model

Latest toolchain versions on the `0xc` component model binary version.

### Component Tooling Crates

Latest [wasm-tools](https://github.com/bytecodealliance/wasm-tools) crates:

| Library       | Version                                                |
|---------------|--------------------------------------------------------|
| wasm-compose  | [0.2.15](https://crates.io/crates/wasm-compose/0.2.15) |
| wasm-encoder  | [0.27.0](https://crates.io/crates/wasm-encoder/0.27.0) |
| wasm-metadata | [0.6.0](https://crates.io/crates/wasm-metadata/0.6.0)  |
| wasmparser    | [0.105.0](https://crates.io/crates/wasmparser/0.105.0) |
| wasmprinter   | [0.2.57](https://crates.io/crates/wasmprinter/0.2.57)  |
| wat           | [1.0.64](https://crates.io/crates/wat/1.0.64)          |
| wit-component | [0.9.0](https://crates.io/crates/wit-component/0.9.0)  |
| wit-parser    | [0.7.1](https://crates.io/crates/wit-parser/0.7.1)     |

### Guest Bindgen

Latest [wit-bindgen](https://github.com/bytecodealliance/wit-bindgen) guest bindgen versions:

| Language               | Version                                                         |
|------------------------|-----------------------------------------------------------------|
| wit-bindgen-c          | [0.6.0](https://crates.io/crates/wit-bindgen-c/0.6.0)           |
| wit-bindgen-go         | [0.6.0](https://crates.io/crates/wit-bindgen-go/0.6.0)          |
| wit-bindgen-rust       | [0.6.0](https://crates.io/crates/wit-bindgen-rust/0.6.0)        |
| wit-bindgen-teavm-java | [0.6.0](https://crates.io/crates/wit-bindgen-teamvm-java/0.6.0) |

## `b4c8509a` - WASI (_22 May 2023_)

Preview2 has now been moved into the Wasmtime repo, the version can be tracked by the Wasmtime release hash.

Latest supported Wasmtime release: `b4c8509a9d479feda6082d879daee7041a3ca0b9`

### WASI

* [WIT Definitions](https://github.com/bytecodealliance/wasmtime/tree/b4c8509a9d479feda6082d879daee7041a3ca0b9/crates/wasi-preview1-component-adapter/wit)
* [Release with Preview1 to Preview2 Adapter Binaries](https://github.com/bytecodealliance/wasmtime/releases/tag/dev)

### Runtimes

Latest component runtime versions on Component Model `0xc` and WASI `b4c8509a`:

| Runtime       | Version                                                              |
|---------------|----------------------------------------------------------------------|
| wasmtime      | [dev](https://github.com/bytecodealliance/wasmtime/releases/tag/dev) |
| jco transpile | _Pending_                                                            |

### Component Producers

Latest component producer versions on Component Model `0xc` and WASI `b4c8509a`:

| Runtime         | Version   |
|-----------------|-----------|
| ComponentizeJS  | _Pending_ |
| cargo-component | _Pending_ |
| componentize-py | _Pending_ |

## `e4c04bcf` - WASI (_18 May 2023_)

In the deprecated [preview2-prototyping](https://github.com/bytecodealliance/preview2-prototyping) repo.

Latest supported Wasmtime release: `e4c04bcfbd11c42c27c28984948d501a3e168121`

### WASI

* [WIT Definitions](https://github.com/bytecodealliance/preview2-prototyping/tree/e4c04bcfbd11c42c27c28984948d501a3e168121/wit)
* [Release with Preview1 to Preview2 Adapter Binaries](https://github.com/bytecodealliance/preview2-prototyping/releases/tag/latest)

### Runtimes

Latest component runtime versions on Component Model `0xc` and WASI `e4c04bcf`:

| Runtime       | Version                                                                   |
|---------------|---------------------------------------------------------------------------|
| wasmtime      | [9.0.1](https://github.com/bytecodealliance/wasmtime/releases/tag/v9.0.1) |
| jco transpile | [0.7.0](https://www.npmjs.com/package/@bytecodealliance/jco/v/0.7.0)      |

### Component Producers

Latest component producer versions on Component Model `0xc` and WASI `e4c04bcf`:

| Runtime         | Version                                                                                                       |
|-----------------|---------------------------------------------------------------------------------------------------------------|
| ComponentizeJS  | [0.0.7](https://www.npmjs.com/package/@bytecodealliance/componentize-js/v/0.0.7)                              |
| cargo-component | [de4f641f](https://github.com/bytecodealliance/cargo-component/tree/de4f641fd3e5dcb094fcaa73b1244ba7b2d59d44) |
| componentize-py | [0887219](https://github.com/dicej/componentize-py/releases/tag/canary)                                       |





