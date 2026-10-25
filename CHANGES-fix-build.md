# Changes on `markhm/djunits` branch `fix/siprefix-factor`

Proposed change for consideration; nothing here has been submitted upstream.
Base: `averbraeck/djunits` `main` at `65fb0a47` ("Issue #178. Remove link to site build documentation").

## Building `main` locally

`pom.xml` now inherits from `org.djutils:djutils-build-parent:0.1`, which in turn unpacks
`org.djutils:djutils-build-config:0.1`. Neither is on Maven Central yet, so `mvn install` fails with
*"Non-resolvable parent POM for org.djunits:djunits:6.1.0"*. No change was made for this; the build works after
installing both repositories locally, unchanged:

```
gh repo clone averbraeck/djutils-build-config && (cd djutils-build-config && mvn install)
gh repo clone averbraeck/djutils-build-parent && (cd djutils-build-parent && mvn install)
```

## Fix: exact SI prefix factors

| Area | Problem | Change |
|---|---|---|
| `SIPrefix` constructor | The factor is computed as `Math.pow(10.0, exponent)`. `Math.pow` may be 1 ulp off the correctly rounded result, and does so for yocto on JDK 25 / arm64: `1.0000000000000001E-24` instead of `1.0E-24`. `SIPrefixTest.testUnitPrefixesPresenceAndValues` fails (`expected: <1.0E-24> but was: <1.0000000000000001E-24>`), which stops `mvn install`. | Compute the factor as `Double.parseDouble("1E" + exponent)`, which is always the double nearest to 10^exponent, independent of JDK and platform. No test changes. |

Main-code change: SI prefix factors are now the correctly rounded powers of ten, i.e., identical to the literals
`1.0E-24`, `1.0E3`, etc. Where `Math.pow` was already exact, nothing changes.

## Verification

- JDK 25 (Homebrew OpenJDK 25.0.4.1, macOS arm64): `mvn install` — `BUILD SUCCESS`, 1232 tests, 0 failures.
- Without the fix, on the same setup: 1 failure (`SIPrefixTest`, see above).
- JDK 17/21: not run locally.
