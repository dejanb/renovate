# Reproduce a hash-pinned update against TestPyPI

Run Renovate against this branch as the default branch of a test repository.
It updates `twine` from 1.5.0 to 1.6.2 using the index in `requirements.txt`.
The expected PR contains one hash for the wheel. A second hash for the source archive shows that the update took hashes from public PyPI.

[TestPyPI release files](https://test.pypi.org/pypi/twine/1.6.2/json) · [PyPI release files](https://pypi.org/pypi/twine/1.6.2/json)
