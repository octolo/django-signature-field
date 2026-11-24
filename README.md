# django-signature-field

Django field for storing canvas signatures as binary data or image files.

## Purpose

Store signature pad output in the database either as a binary blob (default) or as an uploaded PNG file.

## Installation

```bash
pip install django-signature-field
```

## Quick Start

```python
from django.db import models
from signature import SignatureField


class Contract(models.Model):
    title = models.CharField(max_length=100)

    # Default: binary storage
    signature = SignatureField()

    # Or explicitly as blob
    signature_blob = SignatureField(field_type="blob")

    # Or as image file
    signature_image = SignatureField(field_type="image", upload_to="signatures/")
```

## Input formats

The field accepts:

- Raw bytes
- Base64 text
- Data URLs (`data:image/png;base64,...`)

## Field modes

| `field_type` | Storage | Django field |
|--------------|---------|--------------|
| `"blob"` (default) | Raw PNG bytes in database | `BinaryField` |
| `"image"` | PNG file on storage | `ImageField` |

## Development

CI checks the Python/Django test matrix, Bandit (medium/high confidence and
severity), runtime dependency advisories, and package builds. Ruff findings are
reported but temporarily non-blocking.

```bash
pip install -e ".[dev]"
pytest
```

## License

MIT

## CI packaging check

CI also installs the built wheel(s) in a clean environment and checks their
dependencies and imports without publishing. This installation check is
non-blocking during the initial rollout.

## Local audit

Install the project's development/test dependencies (including both local
packages where applicable), plus the audit tools:

```bash
python -m pip install ruff mypy bandit pip-audit vulture radon xenon pytest pytest-django pytest-cov build twine
make audit
```

Use the activated environment's Python, or pass `make audit PYTHON=/path/to/python`.
On systems without Make, run `python scripts/audit.py` directly. Git is required;
the geoaddress widget tests also require Node.js. The audit reports missing test
suites and runs all available checks even when earlier checks fail.
Xenon checks the absolute C, module B, and average A complexity thresholds. Existing
lint, typing, security, dependency, or test findings can make the audit fail.
CI also runs this audit as a non-blocking job and separately reports Radon maintainability without imposing a threshold.
