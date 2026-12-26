<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/island-night.webp">
    <source media="(prefers-color-scheme: light)" srcset="./assets/island-day.webp">
    <img src="./assets/island-day.webp" width="100%" alt="wenjinglabs — a lighthouse on a floating island of sea glass">
  </picture>
</p>

I build Minecraft launcher tools and work on ARM64 binary translation.

## [opencore](https://github.com/wenjinglabs/opencore)

A **Rust** launcher core for Minecraft: Java Edition on Android. Its **Kotlin** API handles game downloads, mod loaders and Java runtimes.

[Sample](https://github.com/wenjinglabs/opencore/tree/main/sample) · [Docs](https://github.com/wenjinglabs/opencore/blob/main/README.en.md) · [中文](https://github.com/wenjinglabs/opencore/blob/main/README.md) · `Apache-2.0`

## [openbridge](https://github.com/wenjinglabs/openbridge)

A **C++20** dynamic translator that runs a subset of ARM64 code on x86-64. Includes an Android Native Bridge plugin and Windows command-line tools.

[Releases](https://github.com/wenjinglabs/openbridge/releases) · [Build](https://github.com/wenjinglabs/openbridge/blob/main/docs/BUILD.md) · [Design](https://github.com/wenjinglabs/openbridge/blob/main/docs/ARCHITECTURE.md) · `Apache-2.0`
