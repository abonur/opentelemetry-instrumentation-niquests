# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.1.0] - 2026-06-08

### Added

- Initial standalone release of `opentelemetry-instrumentation-niquests`.
- Tracing of synchronous (`niquests.Session`) and asynchronous
  (`niquests.AsyncSession`) HTTP requests.
- HTTP client duration metrics (old and new semantic conventions).
- Niquests-specific telemetry derived from `conn_info`: TLS protocol version,
  TLS cipher, OCSP/CRL revocation status, destination IP/port, and connection
  sub-duration histograms (DNS resolution, TCP establishment, TLS handshake,
  request send).
- Request/response hooks, configurable duration histogram boundaries,
  header capture/sanitization, and URL exclude lists via
  `OTEL_PYTHON_NIQUESTS_EXCLUDED_URLS`.
- Lazy response support (`Session(multiplexed=True)`): spans and
  connection-level attributes are recorded; status code and response headers
  are not, as they are not available at send time.

[0.1.0]: https://github.com/abonur/opentelemetry-instrumentation-niquests/releases/tag/v0.1.0
