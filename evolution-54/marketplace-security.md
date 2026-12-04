# Marketplace security

A listing is not trust. Submissions are schema-validated (license, protocol version, category, trust
level), then reviewed. Integrity is the release archive SHA-256. Deprecation is explicit and hides
the package by default. Community packages must never override core authorization: enforcement runs
in the boundary, not in a package.
