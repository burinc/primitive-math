# primitive-math for jolt

The published [primitive-math](https://github.com/clj-commons/primitive-math)
(both the deprecated `primitive-math` ns and `clj-commons.primitive-math`),
with its bundled Java `Primitives` class replaced by jolt class-model statics
(`primitive-math.jolt-shim`). Long arithmetic wraps to 64 bits and the casts
narrow like the JVM's. On jolt there are no primitive types, so the point is
COMPATIBILITY — code written against primitive-math (clj-uuid's bitmop) runs
unchanged — not speed.

```clojure
{:deps {primitive-math/primitive-math
        {:git/url "https://github.com/jolt-lang/primitive-math" :git/sha "..."}}}
```

## Releasing

`CHANGELOG.md` lists changes under `## [Unreleased]` as they merge. To cut a
release:

1. In a PR, move those entries under a new `## [X.Y.Z] - YYYY-MM-DD` heading,
   leave `## [Unreleased]` empty above it, and merge.
2. Tag the merge commit on main and push the tag:
   `git tag -a vX.Y.Z -m vX.Y.Z <sha> && git push origin vX.Y.Z`.

The tag runs `.github/workflows/release.yml`: the checks run against the
tagged commit, the tag is checked to be on main, and a GitHub release is
published with that version's changelog section as its notes. The
[cascade](https://github.com/jolt-lang/ci-builds) also tags this repo when it
moves a jolt-lang pin; a tag with no changelog section gets GitHub's generated
notes instead. A tag that fails makes no release. Fix forward and tag the next
version.
