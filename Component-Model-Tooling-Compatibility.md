# `0xd` - Component Model (_05/2023 - Present_)

Latest toolchain versions on the `0xd` component model binary version.

### Component Tooling Crates

Latest [wasm-tools](https://github.com/bytecodealliance/wasm-tools) crates:

| Library       | Version                                                |
|---------------|--------------------------------------------------------|
| wasm-compose  | [0.2.17](https://crates.io/crates/wasm-compose/0.2.17) |
| wasm-encoder  | [0.29.0](https://crates.io/crates/wasm-encoder/0.29.0) |
| wasm-metadata | [0.8.0](https://crates.io/crates/wasm-metadata/0.8.0)  |
| wasmparser    | [0.107.0](https://crates.io/crates/wasmparser/0.107.0) |
| wasmprinter   | [0.2.59](https://crates.io/crates/wasmprinter/0.2.59)  |
| wat           | [1.0.66](https://crates.io/crates/wat/1.0.66)          |
| wit-component | [0.11.0](https://crates.io/crates/wit-component/0.11.0)|
| wit-parser    | [0.8.0](https://crates.io/crates/wit-parser/0.8.0)     |

### Guest Bindgen

Latest [wit-bindgen](https://github.com/bytecodealliance/wit-bindgen) guest bindgen versions:

| Language               | Version                                                         |
|------------------------|-----------------------------------------------------------------|
| wit-bindgen-c          | [0.7.0](https://crates.io/crates/wit-bindgen-c/0.7.0)           |
| wit-bindgen-go         | [0.7.0](https://crates.io/crates/wit-bindgen-go/0.7.0)          |
| wit-bindgen-rust       | [0.7.0](https://crates.io/crates/wit-bindgen-rust/0.7.0)        |
| wit-bindgen-teavm-java | [0.7.0](https://crates.io/crates/wit-bindgen-teamvm-java/0.7.0) |

## `dev` - WASI (_13 June 2023_)

In the Wasmtime repo tagged as the `dev` release.

### WASI

* [WIT Definitions](https://github.com/bytecodealliance/wasmtime/tree/main/crates/wasi/wit)
* [Release with Preview1 to Preview2 Adapter Binaries](https://github.com/bytecodealliance/wasmtime/releases/tag/dev)

### Runtimes

Latest component runtime versions on Component Model `0xc` and WASI `e4c04bcf`:

| Runtime       | Version                                                                   |
|---------------|---------------------------------------------------------------------------|
| wasmtime      | [9.0.4](https://github.com/bytecodealliance/wasmtime/releases/tag/v9.0.4) |
| jco transpile | [0.8.0](https://www.npmjs.com/package/@bytecodealliance/jco/v/0.8.0)      |

### Component Producers

Latest component producer versions on Component Model `0xc` and WASI `e4c04bcf`:

| Producer        | Version                                                                                                       |
|-----------------|---------------------------------------------------------------------------------------------------------------|
| ComponentizeJS  | _Pending_                                                                                                     |
| cargo-component | [df2eb263](https://github.com/bytecodealliance/cargo-component/tree/df2eb2633fa6d0c234372fb0471b8e9867d135c6) |
| componentize-py | _Pending_                                                                                                     |

# `0xc` - Component Model (_02/2023 - 05/2023_)

Latest toolchain versions on the `0xc` component model binary version.

### Component Tooling Crates

Latest [wasm-tools](https://github.com/bytecodealliance/wasm-tools) crates:

| Library       | Version                                                |
|---------------|--------------------------------------------------------|
| wasm-compose  | [0.2.16](https://crates.io/crates/wasm-compose/0.2.16) |
| wasm-encoder  | [0.28.0](https://crates.io/crates/wasm-encoder/0.28.0) |
| wasm-metadata | [0.7.0](https://crates.io/crates/wasm-metadata/0.7.0)  |
| wasmparser    | [0.106.0](https://crates.io/crates/wasmparser/0.106.0) |
| wasmprinter   | [0.2.58](https://crates.io/crates/wasmprinter/0.2.58)  |
| wat           | [1.0.65](https://crates.io/crates/wat/1.0.65)          |
| wit-component | [0.10.0](https://crates.io/crates/wit-component/0.10.0)|
| wit-parser    | [0.7.1](https://crates.io/crates/wit-parser/0.7.1)     |

### Guest Bindgen

Latest [wit-bindgen](https://github.com/bytecodealliance/wit-bindgen) guest bindgen versions:

| Language               | Version                                                         |
|------------------------|-----------------------------------------------------------------|
| wit-bindgen-c          | [0.6.0](https://crates.io/crates/wit-bindgen-c/0.6.0)           |
| wit-bindgen-go         | [0.6.0](https://crates.io/crates/wit-bindgen-go/0.6.0)          |
| wit-bindgen-rust       | [0.6.0](https://crates.io/crates/wit-bindgen-rust/0.6.0)        |
| wit-bindgen-teavm-java | [0.6.0](https://crates.io/crates/wit-bindgen-teamvm-java/0.6.0) |

## `e4c04bcf` - WASI (_18 May 2023_)

In the deprecated [preview2-prototyping](https://github.com/bytecodealliance/preview2-prototyping) repo.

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

| Producer        | Version                                                                                                       |
|-----------------|---------------------------------------------------------------------------------------------------------------|
| ComponentizeJS  | [0.0.7](https://www.npmjs.com/package/@bytecodealliance/componentize-js/v/0.0.7)                              |
| cargo-component | [de4f641f](https://github.com/bytecodealliance/cargo-component/tree/de4f641fd3e5dcb094fcaa73b1244ba7b2d59d44) |
| componentize-py | [0887219](https://github.com/dicej/componentize-py/releases/tag/canary)                                       |





