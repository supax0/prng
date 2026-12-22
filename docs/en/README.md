<div align="center">

<img src="https://raw.githubusercontent.com/sultan-language/sultanc-vscode/main/icons/sultanc-logo.svg" alt="SultanC" width="80">

# prng

**Repeatable pseudo-random numbers**

<img src="https://img.shields.io/badge/license-MIT-blue" alt="MIT">

[العربية](../../README.md) · **English**

</div>

A generator that produces the same sequence for the same seed, on every system. It suits simulations, games and tests, where a run must be repeatable.

## Features

- Integers, integers in a range, booleans and bytes
- Works with the standard library's random distributions

## Installation

With [Supax](https://github.com/sultan-language/supax), in the project's directory:

```sh
supax add prng
```

## Modules

| Module | Arabic name | Contents |
|---|---|---|
| `prng` | `مولد_عشوائي` | The generator |

## Notes

- The numbers are predictable. For keys, tokens and passwords, use the standard library's `std.random.system`.

## License

[MIT](../../LICENSE)
