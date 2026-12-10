# ShrimpLab engineering documents

ShrimpLab is my water-quality monitor for a Caridina shrimp tank. Its node, SL-NODE-001, is an ESP32-S3 that reads
pH, TDS, water temperature, and air temperature, humidity and pressure (BME280) every 5 seconds and publishes them
over mutually authenticated TLS (MQTT) into PostgreSQL with TimescaleDB.

These are the published copies of its engineering documents.

| Document | Title | Revision | Date |
|---|---|---|---|
| [SL-DOC-001](SL-DOC-001.redacted.md) | Wiring Schematic & Netlist | A | 2026-06-12 |
| [SL-DOC-003](SL-DOC-003.redacted.md) | Calibration & Commissioning Record | D | 2026-06-17 |
| [SL-DOC-004](SL-DOC-004.redacted.md) | Firmware Reference | F | 2026-06-23 |
| [SL-DOC-005](SL-DOC-005.redacted.md) | TDS→pH Coupling: Root Cause & Mitigation | A | 2026-06-14 |
| [SL-DOC-006](SL-DOC-006.redacted.md) | Data Pipeline & Logging Architecture | E | 2026-06-19 |
| [SL-DOC-008](SL-DOC-008.redacted.md) | Documentation Redaction & Publication Workflow | B | 2026-12-09 |

## How these copies are made

Each file is converted from its Word original with pandoc and run through the redaction step in SL-DOC-008.
Infrastructure identifiers (addresses, host, container, database and account names, node and certificate names, the
internal domain, the MQTT topic root) and the author's name become placeholders in angle brackets, such as
`<DB_HOST>`, and figures are left out. A check then confirms that no listed value survived, and gitleaks scans for
credentials.

Not published: the Word originals, the redaction script, SL-DOC-002 (bill of materials) and SL-DOC-007 (backend
infrastructure), which the documents still cite.

## AI use

Written with Claude, Anthropic's AI assistant, which drafted and revised the text in working sessions with me. The
build, wiring and calibration measurements the documents record are mine, and so are the decisions.

## License

The documents are licensed under [CC BY 4.0](LICENSE). © 2026 Malcolm McCarthy.
