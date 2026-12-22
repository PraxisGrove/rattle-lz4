# rattle-lz4

LZ4 Block & LZ4 Frame Format v1.6.1 (`0x184D2204`) compression/decompression with `XXH32` header/content checksums & output-bomb guards — part of the `PraxisGrove` Pure-Rattle extended standard library (`rattle-stdx`).

## Targets

- `//rattle_lz4`: Pure-Rattle library targeting `x86_64-linux`.
- `//rattle_lz4_test`: Unit test suite.
- `formal/src/Lib.antt`: Mechanized AnTT formal verification suite (checked by both `antt` fast kernel and `antt-core` Aeneas-proved kernel).

## License

Apache-2.0
