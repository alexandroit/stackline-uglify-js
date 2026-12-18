# Changelog

## 1.0.7 - 2026-12-18

- CI and release builds run on the Node.js 24.24.0 security release (Node.js 22 and 26 lanes moved to 22.24.0 and 26.15.1 where tested).
- `npm audit` of the development install reports 0 vulnerabilities.

## 1.0.6 - 2026-11-04

- Update development dependency constraints and CI runtimes for reviewed security advisories.
- Preserve the public runtime API; validate the packed package with the existing consumer tests.


## 1.0.2 - 2026-09-28

- Pin verified Stackline maintenance forks under the existing dependency import names; see `DEPENDENCY_UPDATES.md`.
- Preserve the package API, supported runtimes, upstream comparison tests, and original licenses.

## 1.0.1 (2026-09-28)

- Standardize package documentation, preserve the API reference and upstream attribution, and add Stackline community links.
- Add focused npm discovery keywords and consistent repository metadata.
- Keep runtime behavior and dependency versions unchanged.
- Correct the pinned artifact-upload action commit while preserving the publish.yml workflow and Prod environment.
