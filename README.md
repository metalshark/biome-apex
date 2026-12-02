# biome-apex

Salesforce Apex language support for [Biome](https://biomejs.dev/): parsing, formatting and linting of `.cls` and `.trigger` files, delivered as a WebAssembly language plugin.

## Status

Planned. Nothing is built yet. This repository will follow the same layout as its sibling, [biome-l4g](https://github.com/metalshark/biome-l4g), once the language plugin interface it depends on has settled.

## How it will work

Biome does not load third-party languages today. Language plugins are a proposed extension: a plugin is a WebAssembly component that parses, formats and lints one language, and Biome loads it from `biome.json`, runs it in a sandbox and shows its results through the command line and the language server, as for a built-in language.

## Licence

Licensed under either of the [MIT licence](LICENSE-MIT) or the [Apache License, Version 2.0](LICENSE-APACHE), at your option, as Biome is.
