# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- The published [primitive-math](https://github.com/clj-commons/primitive-math) sources (both the deprecated `primitive-math` namespace and `clj-commons.primitive-math`) with one added require, so code written against primitive-math, such as clj-uuid's bitmop, runs unchanged on jolt.
- `primitive-math.jolt-shim` replaces the library's bundled Java `Primitives` class with jolt class-model statics, registered under every spelling the two artifacts import. Long arithmetic wraps to 64 bits by MOD arithmetic, shifts mask their count, `>>>` shifts the unsigned value and casts narrow like the JVM's. Bit ops reject BigInt operands here as on the JVM, so there are no 64-bit bit-mask constants.
- A test suite of 14 checks, with expected values measured on OpenJDK 20 and clj-commons 1.0.1.
