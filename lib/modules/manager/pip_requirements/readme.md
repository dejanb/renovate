Supports `requirements.txt` and `requirements.pip` files.
The default file pattern is fairly flexible, to try to catch similarly named ones too (eg `requirements-*.txt` `requirements.*.txt` `requirements-*.pip` and `requirements.*.pip`) but may be extended/changed.

For hash-pinned requirements, Renovate asks `hashin` for the hashes from the registry that supplied the selected version.
For a private index, configure a `pypi` host rule with its URL, username and password.
Custom indexes need the PyPI JSON API. Authenticated indexes and indexes mounted under a path prefix need a version of `hashin` that accepts the index URL on standard input (`--index-url -`).
