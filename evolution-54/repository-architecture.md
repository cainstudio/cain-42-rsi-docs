# Repository architecture

One monorepo, one release archive. Boundary is defined by `opensource/OPEN-CORE-MANIFEST.json`
(276 files at 0.1.3, now larger) with an import-boundary check: 0 imports into commercial code.

Rationale: the components share the protocol and tests; splitting repositories would duplicate the
protocol and multiply release steps without a technical gain. A future split requires a stable
protocol and independent maintainers.
