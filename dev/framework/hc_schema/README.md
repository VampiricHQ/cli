# Hemocortex schema reader

This workspace member carries five unmodified files from the [Hemocortex schema package](https://github.com/VampiricHQ/hemocortex) development tree, version 0.1.0, and a standalone worker report decoder from the same tree. Upstream owns the document and report formats. The CLI reads files, renders types, submits the original bytes for review and validates recovery drill and worker activity reports. The server owns permissions and applies changes.

Refresh the five schema files together from the upstream `schema/` directory. Copy `jobs/activity_report.blood` separately. Its only local change is the first line, from `namespace hc_jobs` to `namespace hc_schema`. The original SHA-256 is `e2852ebc86c838eaf0adcdd58307ca345983bf3b1e6dee3eafefe7a66760bf11`. Verify the remaining lines match exactly. Copy the repository license and run `blood test --frozen --engine native hc_schema/ vamp/backend_schema_tests.blood vamp/db_worker_tests.blood` from the prepared CLI workspace. The distribution includes the upstream license.

| File | SHA-256 |
| --- | --- |
| package.blood | `79b713585de9216ed5b4285921f511f190889581965f13b8bccacc8d19e3c408` |
| document.blood | `fd73810b65fc82da50d46b1359e0448f8aacebbc9ee49319429e11ba872b4e62` |
| document_tests.blood | `09c2af68c65f7c5c0fe2402ad4507c5b19f2bff29d589a66edc43e47c95332e0` |
| recovery_report.blood | `392aa25fa83520d80dad9ba98c447fcb623c35d6f1382cf27283eeeec16df203` |
| recovery_report_tests.blood | `73a4118bb4a30d98d87072fbb081d5016edff469b7b30051599c590558c4e379` |
| activity_report.blood | `804cdb8b68a6cf69736379cb53344ec607111a7bbe455276948b4dd2217da200` |
