# orbit-cloud-azure: development

The supported Python range is declared in `pyproject.toml`. Local checks do not establish hosted CI or cloud-service compatibility.

```bash
python -m pip install -e '.[dev]'
pytest
ruff check src tests
ruff format --check src tests
mypy
python -m pip install --upgrade 'setuptools>=84.1.0'
pip-audit --skip-editable --progress-spinner off
python -m build
```

Provider tests use fake SDK clients and do not require cloud credentials. Live inventory checks must be separately opted in and run against a dedicated non-production account/project/subscription.

The current local quality matrix passes on CPython 3.11, 3.12, 3.13, and 3.14: all 4 tests, Ruff
lint and format checks, strict mypy, and wheel/sdist builds pass on each interpreter. These checks
use fake Resource Graph and credential clients; they do not verify Azure role assignments, service
availability, or hosted CI.

## Release readiness

Before publishing a release, verify the exact source revision, SDK set, and built artifacts:

- Require hosted Python 3.11–3.14 CI, dependency audit, and wheel/source builds on the candidate
  commit. CI installs each archive into a separate temporary target without resolving dependencies
  and verifies imports from both. Inspect metadata and archive contents; fake-client local results
  do not establish hosted CI or live Azure behavior.
- Check supported `azure-mgmt-resourcegraph` and `azure-identity` versions against the async query,
  continuation, timeout, and credential/client lifecycle APIs used by the adapter.
- Preserve fake-backed coverage for subscription-scope validation, parameter-safe resource type and
  location filters, stable ordering and paging, provider truncation reported as partial, identity
  errors, cancellation, bounded concurrency, and close behavior.
- Verify least-privilege read scope, DefaultAzureCredential/workload identity configuration, and
  subscription-only inventory boundaries. Keep arbitrary KQL unsupported, and ensure tags, raw
  properties, provider payloads, sensitive identifiers, and continuation tokens are not exposed in
  logs or errors.
- Confirm changelog, supported Python range, package metadata, and alpha status match the release.
  Any live query must be separately opted in and use a dedicated non-production subscription.
