# phonenumber (Pure Blood)

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/phonenumber/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/phonenumber/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-apache2.svg" alt="Apache-2.0"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/phonenumber@v0.1.0`
> **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Text, Unicode & Templates

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.541 ms | 933.717 ms | **Blood 1725.59× faster** |
| WASM32 `Oz` gz | 71.8 KiB | 500.3 KiB | -86% |
| Native ELF / RSS | 302.8 KiB / 1704 KiB | 2943.2 KiB / 23572 KiB | -90% ELF |
| LLVM Tests | 17/17 passed (1.20s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Pure **Blood `v0.0.26`** port of [`phonenumber 0.3.10+9.0.33`](https://github.com/whisperfish/rust-phonenumber) powered by Google `libphonenumber 9.0.33` metadata: international phone number parsing, validation, classification, and formatting (**E.164**, **International**, **National**, and **RFC 3966**).

- **100% pure Blood:** `caps: []`, `0 unsafe`, `0 extern service`, `0` external dependencies (`std` only), freestanding `wasm32-unknown-unknown` compatible.
- **Complete global metadata:** all **254 territories** (all 245 CLDR ISO-3166 alpha-2 countries + all 9 non-geographical `001` ITU-T calling codes: `+800`, `+808`, `+870`, `+878`, `+881`, `+882`, `+883`, `+888`, `+979`) precompiled into **108.5 KB** of read-only static `.rodata` tables with O(1) calling-code lookup and zero startup deserialization.
- **Zero-allocation hot paths** (compiler-verified `@budget(max_heap_allocs: 0)`): `is_viable`, `parse_fixed`, `is_valid`, `is_possible`, `is_possible_with_reason`, `number_type`, `country_id`, `format_into`, `format_fixed_into`, and `CountryId` lookups.

## Quick Example

```blood
namespace example

pub fn demo() -> str fails { phonenumber.ParseError, phonenumber.FormatError } {
    let br = phonenumber.parse(.Some(.BR), "(11) 98765-4321 ext. 101")?
    assert br.is_valid()
    assert br.number_type() == .Mobile
    assert br.country_id() == .Some(.BR)
    assert br.format(.E164)? == "+5511987654321"
    assert br.format(.International)? == "+55 11 98765-4321 ext. 101"
    assert br.format(.National)? == "(11) 98765-4321 ext. 101"
    br.format(.Rfc3966)? // "tel:+55-11-98765-4321;ext=101"
}
```

### Zero-Allocation Path (`@budget(max_heap_allocs: 0)`)

```blood
namespace example

pub fn format_batch(input: str, mut out: std.bytes.Bytes) -> bool
    fails { phonenumber.ParseError, phonenumber.FormatError }
{
    let num: phonenumber.PhoneNumberFixed = phonenumber.parse_fixed(.Some(.US), input)?
    phonenumber.format_fixed_into(num, .International, mut out)?
    num.is_valid()
}
```

## API Overview

| Module | Public API | Notes |
|---|---|---|
| `country.blood` | `CountryId` (245 ISO-3166 alpha-2 variants), `from_iso`, `from_iso_ignore_case`, `to_iso`, `to_index`, `from_index`, `country_code`, `main_country_for_code`, `is_valid_country_code` | O(log N) ISO lookup, O(1) calling-code lookup; 0 allocs |
| `parser.blood` | `parse`, `parse_str`, `parse_fixed` | RFC 3966 `tel:` URIs (`;ext=`, `;phone-context=`, `;isub=`), vanity alpha-to-digit, Unicode/fullwidth decimal digits, IDD & national prefix stripping, carrier code transforms, strict 2..=17 digit NSN bounds |
| `validator.blood` | `is_viable`, `is_valid`, `is_possible`, `is_possible_with_reason`, `number_type`, `country_id` (+ `*_fixed` variants) | Exact libphonenumber 9.0.33 descriptors across 11 number types; 0 allocs |
| `formatter.blood` | `format`, `format_into`, `format_fixed`, `format_fixed_into`, `Mode` (`E164`, `International`, `National`, `Rfc3966`) | National prefix rules (`$NP`, `$FG`), domestic carrier rules (`$CC`), preferred extension prefixes, RFC 3966 separator collapsing |
| `types.blood` | `PhoneNumber`, `PhoneNumberFixed`, `CountryCode`, `Source`, `NationalNumber`, `Type`, `Validation`, `ParseError`, `FormatError` | Preserves Italian leading zeros (`zeros: u8`) and exact source provenance |
| `pattern.blood` | `Captures` + internal precompiled digit-regex bytecode VM | Leftmost-first greedy PCRE/Rust-`regex` semantics, fixed 32-frame stack, 0 allocs |

## Parity & Coverage vs Upstream `phonenumber 0.3.10+9.0.33`

| Capability | Coverage | Notes |
|---|---|---|
| Territory metadata (`PhoneNumberMetadata.xml` 9.0.33) | **254 / 254 (100%)** | All 245 CLDR countries + all 9 non-geo `001` calling codes |
| Number parsing (E.164, National, IDD, RFC 3966, vanity, Unicode digits, extensions, carriers) | **Full parity** | Ports upstream parser rules, carrier transforms (`BR`, `AR`, `AU`, `CO`, `JP`, etc.), and GHSA-whhr-7f2w-qqj2 / GHSA-mjw4-jj88-v687 zero-panic regressions |
| Validation & classification (`is_viable`, `is_valid`, `is_possible`, `number_type`) | **Full parity** | All 11 libphonenumber descriptor types; `is_valid` and `number_type` consistently preserve Italian leading zeros |
| Formatting (`E164`, `International`, `National`, `Rfc3966`) | **Full parity** | All 759 national & international format rules and 19 templates |
| Custom runtime XML database loading (`Database::load` / `Database::parse`) | Not included | Static precompiled tables only (keeps `caps: []` and zero XML/regex-compiler footprint) |
| Offline geocoding / carrier-name text (`assets/geocoding`, `assets/carrier`) | Not included | Same as upstream Rust `phonenumber 0.3.10+9.0.33` |

## Verification

```sh
blood check
blood lint
blood test --engine vm
```

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `phonenumber` 0.3.10+9.0.33 using identical fixtures, identical FNV-1a 64-bit output checksums (`10806112247199027974`), ABBA interleaving, and `5×` liveness gates. Full harness and all 340 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** Workload `337-phonenumber` — International Phone Number Parsing, Validation & 4-Mode Formatting (`phonenumber`)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.541 ms/call | 933.717 ms/call | **Blood 1725.59× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 1704 KiB | 23572 KiB | -93% |
| **Native ELF binary** (stripped release) | 302.8 KiB | 2943.2 KiB | -90% |
| **Release build time** (cold) | 2.1s | 19.7s | 9.4× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 1.043 ms/call | 1221.180 ms/call | **Blood 1170.27× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 172.2 KiB / **75.6 KiB** | 2129.7 KiB / 582.1 KiB | -87% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 145.2 KiB / **71.8 KiB** | 1770.3 KiB / 500.3 KiB | -86% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=17 executed=17 passed=17 failed=0 skipped=0 refused=0` (1.20s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 1725.59× faster natively** (`0.541 ms` vs `933.717 ms`) and **Blood is 1170.27× faster in WASM32** (-86% `Oz` gz), with `0 unsafe`, `caps: []`, -90% native ELF, and -93% Peak RSS.
<!-- blood-libs:benchmarks:end -->

<!-- blood-libs:sponsor:start -->
## Sponsor

<p align="center">
  <a href="https://nerdofertas.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg">
      <img alt="Maintained and sponsored by Nerd Ofertas (nerdofertas.com)" src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg" width="100%">
    </picture>
  </a>
</p>

Maintained and sponsored by [Nerd Ofertas](https://nerdofertas.com/).
<!-- blood-libs:sponsor:end -->

## License & Attribution

Licensed under the **Apache License, Version 2.0** (`LICENSE`).
Ported from [`whisperfish/rust-phonenumber`](https://github.com/whisperfish/rust-phonenumber) `0.3.10+9.0.33` and Google [`libphonenumber`](https://github.com/google/libphonenumber) `9.0.33`. See [`NOTICE.md`](NOTICE.md) for full attribution.
