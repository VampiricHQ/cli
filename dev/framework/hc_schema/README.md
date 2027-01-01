# Hemocortex schema reader

This workspace member is an unmodified offline copy of the [Hemocortex schema package](https://github.com/VampiricHQ/hemocortex) from the development tree, version 0.1.0. The upstream package owns the document format. The CLI reads files, renders types and submits the original bytes for review. The server owns permissions and applies changes.

Refresh the three Blood files together from the upstream `schema/` directory. Copy its repository license and run `blood test --frozen --engine native hc_schema/ vamp/backend_schema_tests.blood` from the prepared CLI workspace. The distribution includes the upstream license.

| File | SHA-256 |
| --- | --- |
| package.blood | `79b713585de9216ed5b4285921f511f190889581965f13b8bccacc8d19e3c408` |
| document.blood | `eaeff344d7b2c5ea244cf51ae22f40e8a9427aa042e022fc5af146d0a8502aa6` |
| document_tests.blood | `2147fd0f18fc557d5c27eeeb6201f42b7f3cf57c51b4ede4ec137c1c41914758` |
