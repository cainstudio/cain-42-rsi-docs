# Marketplace architecture

`cain/ecosystem/catalog.py`: SQLite catalog with publishers, packages and versions. Fields: name,
publisher, category, license, description, verification level, maintenance, protocol versions,
capabilities, security declarations, repository path, artifact + SHA-256.

`cain/ecosystem/cli.py` exposes `catalog`, `search`, `show`, `submit`, `conformance`, `metrics`.
`opensource/ECOSYSTEM-CATALOG.json` is the public artifact. There is no hosted marketplace service.
