# Changelog

All notable changes to `orbit-cloud-azure` are recorded here. This project is in alpha; APIs may change before a stable release.

## Unreleased

- Remove stale local test, lint, type-check, and build results from the development guide.
- Reject unknown Azure truncation metadata instead of reporting the page as complete.
- Document local workspace installation because the Cloud capability and Azure adapter are not
  available on public PyPI.
- Add regression coverage for truncated inventory without a continuation token.

## 0.1.0a1

- Install the built wheel and source distribution into isolated targets and import the installed
  package in CI.

- Initial asynchronous, read-only adapter for the `orbit-cloud` inventory contract.
- Added bounded requests, explicit client lifecycle, sanitized provider errors, and fake-client tests.
- Documented the supported Python 3.11–3.14 range.
