# Orbit Metrics Prometheus: development

This package declares support for `>=3.11,<3.15` in `pyproject.toml`. That declaration is distinct from evidence that hosted CI ran.

Use the checks for each language manifest present in this repository:

### Python package

```bash
python -m pip install -e '.[dev]' build
pytest
ruff check src tests
ruff format --check src tests
mypy
python -m pip install --upgrade 'setuptools>=84.1.0'
python -m pip_audit --skip-editable --progress-spinner off
```

Optional SDKs and live-service tests are described by the package README. Do not run an opt-in live test against a shared or production service unless its own documentation explicitly supports that use.

## Contribution expectations

Add focused regression coverage for behavior changes. Update the README and relevant guide when a contract, configuration option, security property, lifecycle rule, or operational assumption changes. Report the exact versions and services exercised; local checks do not imply hosted CI or release validation.

## Latest local checkpoint (2026-10-10)

The current exporter and route tests passed on CPython **3.11.14, 3.12.14, 3.13.15, and 3.14.7**:
8 tests per interpreter. Ruff lint and formatting, strict mypy, and wheel/sdist builds also passed on
each interpreter. The tests use Orbit's local Core, Metrics, Auth, and Testing checkouts. No live
Prometheus scrape, hosted CI, publication, provenance, or deployment was exercised.

## Release readiness

Before publication, align the alpha version and CPython 3.11–3.14 range in `pyproject.toml`,
`CHANGELOG.md`, and release notes. Inspect the wheel and source distribution for the exporter,
optional Core plugin, license, typing marker, and dependency metadata. Keep route-testing helpers
from `orbit-testing` out of runtime dependencies.

Review exposition and route behavior. Confirm metric-family and generated sample-name collision
checks, the 8 MiB response cap, and the documented response to high cardinality. Preserve the
default `orbit.metrics.read` authorization requirement; Core stores this requirement but does not
evaluate it. Verify examples configure an authenticator and `RoleAuthorizer`, and make public
access an explicit deployment decision with an appropriate separate network boundary. Do not claim
the route is protected by Core when no authorizer is configured.

Check the CLI preview remains local, uses the same exposition renderer as the route, reports only
bounded series/sample counts, and does not emit metric values or make a network request. Review
route composition and permissions against Orbit Auth and Core contracts, including denial behavior
and error response shape.

Separate in-process ASGI/exporter tests from actual scrape evidence. A live scrape check should
record Prometheus client/server versions, auth identity and role, route access/denial behavior,
exposition size/cardinality, collision handling, and scrape response semantics. The in-process
`orbit-testing` transport cannot establish a deployed listener, network boundary, scrape identity,
or Prometheus ingestion; state those limits explicitly.
