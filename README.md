# blood-quantity

Exact money, measurements, temperatures, and logarithmic levels in [Blood](https://blood-lang.org) (zero external dependencies; Blood `std` only).

Part of the [LesCommitters](https://github.com/LesCommitters) exact-quantity family alongside [quantity](https://github.com/LesCommitters/quantity) (Lean 4), [effect-quantity](https://github.com/LesCommitters/effect-quantity) (TypeScript / Effect), and [quantity-spec](https://github.com/LesCommitters/quantity-spec).

## Features

- **Exact arbitrary-precision arithmetic** (`BigInt`, `Rat`, `Decimal`): amounts are exact decimals, unit factors are exact positive rationals, and operations never silently overflow or round.
- **Explicit failure reasons** (`Undefined` via Blood's `fails { Undefined }` effect): `DivisionByZero`, `NonTerminating`, `OutOfDomain`, `OutOfRange`, `KindMismatch`, `Inexact`.
- **Kinds (Dimensions)** ([kind.blood](kind.blood), [tree.blood](tree.blood)): canonical exponent maps over named dimensions (`kg·m·s^-2`, `1`), linear merge, cached hashes, total order, `Interner`, `ProductCache`, and kind trees (`Tree`, `child_kind`, `restrict`, `drop`, `flows_by`, `root`).
- **Units & Vocabularies** ([unit.blood](unit.blood), [vocabulary.blood](vocabulary.blood)): exact rational factors, VIM 1.2 kinds of quantity (`Sv` vs `Gy`, `Bq` vs `Hz`, `J` vs `N·m`, `lm` vs `cd`), unit expression parser (`·`, `*`, `/`, `^`, Unicode superscripts, parenthesized denominators, `µ`/`μ` equivalence), checked vocabularies, conflict-refusing `merge`.
- **Quantities** ([quantity.blood](quantity.blood), [share.blood](share.blood)): value-based equivalence and hashing across units (`1 km == 1000 m`), mixed-unit exact sums via `common_unit`, in-place mutating ops (`add_assign`, `sub_assign`, `times_i64_assign`), G₁-equivariant `divide` and `pow`, 11 explicit `RoundingMode`s (including `Unnecessary`), `round`/`floor`/`ceil`/`truncate`, `divide_and_remainder_with` (`Truncated`, `Floored`, `Euclidean`), `decompose`, largest-remainder `allocate` & `split`, `partition`, `prorate`, `is_multiple_of`, `equals_within`, `equals_within_relative_with` (`Approximately`, `Essentially`), `sum_in`, `sum_all`, `product_all`, `sum_by_kind`, `normalize`, `define_unit`.
- **Columnar Bulk Series** ([series.blood](series.blood)): `QuantitySeries` Struct-of-Arrays (SoA) container storing a shared `Unit`, decimal `scale`, and contiguous `Vec<i64>` mantissas (**8 bytes per quantity** — **24×–29× less memory** than scalar `Quantity`) with 100% exact overflow-safe `sum`, `dot_i64`, `min`, `max`, `mean_rounded`, `add_series`, `sub_series`, `scale_i64_in_place`, and bulk `convert`.
- **Points on affine scales** ([point.blood](point.blood)): `Scale`, `Point` (`absolute`, `difference`, `translate`, `convert`, `convert_rounded`, `format`).
- **SI, Currencies & Defining Constants** ([si.blood](si.blood)): SI vocabulary, 2019 BIPM defining constants (`[h]`, `[e]`, `[k]`, `[N_A]`, `[c]`, `[Δν_Cs]`, `[K_cd]`, `eV`), ISO 4217 currency bases, temperature scales (`kelvin`, `celsius`, `fahrenheit`, `rankine`), exact nanosecond conversions.
- **Logarithmic levels** ([level.blood](level.blood)): `LogScale`, `Level` (`Nothing` / `Finite`), exact levels & gains, certified `level_floor` and `level_nearest` using exact integer power comparisons, `sum_powers`.
- **Codecs** ([codec.blood](codec.blood)): `Notation` presets (`en`, `fr`, `de`, `ch`, `si`, `india`), `Reading` presets (`lenient`, `strict`), Western & Indian grouping, accounting parentheses, prefix/suffix units, TW22/TW23 compact & compound unit selection, preferred units & ladders with rounding promotion, signed `scale` & `significant` digits precision, fractions (`1/60 h`, `1 1/2 h`, `½ h`), compound amounts (`1 km 200 m`), space products (`kg m`), structured read diagnostics (`Codec.decode_classified`), `Compiled` hash-indexed codecs, `pair`, and `Codec.merge`.

## Performance & Memory Architecture

- **Compact inline representations**: 32-byte `BigInt` (zero-alloc inline `i64` for `|x| < 10^18`, Knuth Algorithm D division, Lehmer 2×2 GCD, Karatsuba multiplication, SWAR 8-digit ASCII parsing, `DIGITS2` stack-buffer formatting); 32-byte `Kind` (64-bit bit-packed SI dimensions with zero heap allocations); 64-byte `Rat`/`Decimal` with pure-register `i64` arithmetic; 192-byte `Quantity`.
- **Zero-allocation & single-buffer hot paths**: register-only `Decimal.make_i64` power-of-2/5 reduction, single-buffer `Compiled.encode` (`.AsIs` and `.Compact`), zero-alloc ASCII `try_decode_ascii_fast`, and in-place `Quantity.add_assign` / `sub_assign` / `times_i64_assign`.
- **Columnar `QuantitySeries`**: **8 bytes/quantity** with overflow-safe `i64` → `BigInt` reductions running at **>1.8 billion exact ops/sec** single-threaded on Apple Silicon (`0.52 ns/op` for `sum`, `0.53 ns/op` for `add_series`, `0.99 ns/op` for `dot_i64`).
- **Measured single-threaded library throughput** (`--release`, Apple Silicon):
  - `QuantitySeries.sum` (10M exact elements): **`0.52 ns/op`** (~1.93B ops/s)
  - `QuantitySeries.add_series` (10M exact elements): **`0.53 ns/op`** (~1.88B ops/s)
  - `QuantitySeries.dot_i64` (10M exact elements): **`0.99 ns/op`** (~1.01B ops/s)
  - `Rat` `add`/`mul`/`round_rat`: **`12.7 ns/op`** (~78.8M ops/s)
  - `Quantity` `divide`/`mul`/`compare_same`: **`28.2 ns/op`** (~35.5M ops/s)
  - `Quantity.add_assign`: **`28.7 ns/op`** (~34.8M ops/s)
  - `Compiled.encode` + `decode` (`.AsIs`): **`71.8 ns/op`** (~13.9M ops/s)
  - Full 109,947-case conformance suite (`40.2 MB` JSONL): **~0.10–0.42s** wall-clock, **`48.8 MB`** peak memory footprint.

## `quantity-spec` Conformance

Conforms 100% to [LesCommitters/quantity-spec](https://github.com/LesCommitters/quantity-spec) ([profile.json](profile.json)), including full VIM 1.2 kinds of quantity (no `dimensions-only` relaxation):
- `v0.11.2` `quantity-lean.jsonl` (all 67 operations): **109,947 / 109,947 passed (100%)**

Run the native Blood conformance runner ([spec_runner.blood](spec_runner.blood)):

```bash
blood build quantity.spec.main -o spec-runner --release
./spec-runner /path/to/quantity-lean.jsonl
```

## Usage

```bash
blood check
blood test
blood lint
```

## License

MIT License — see [LICENSE](LICENSE).
