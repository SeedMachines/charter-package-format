# Charter Package Format 1.0 (Public Review Draft)

A charter package is a sealed, versioned, machine-readable document that states, before an autonomous machine is deployed, what it may do, how it is stopped when it leaves those limits, who may authorize what, what it must record, how its performance is reviewed, and which party answers for which part.

This repository holds the format so that anyone can write, read and check a charter package without depending on any one tool.

| File | What it is |
|---|---|
| `charter-package-format-1.0.md` | The specification |
| `charter-package-format-1.0.schema.json` | JSON Schema (draft 2020-12) |
| `validate.py` | Reference validator: `python3 validate.py package.json [previous_version.json]` (needs `pip install jsonschema`) |
| `tests/` | 49 conformance test packages and `manifest.json` with the expected result for each |

A validator conforms if it gives the result `tests/manifest.json` expects for every test package.

**Status.** Public review draft.

**Licence.** The specification is CC BY 4.0; the schema, validator and test packages are MIT. You may build tools that read, write or validate charter packages. These licences grant no patent rights; a royalty-free patent pledge for Basic conformance is planned. See `NOTICE.md`.

**Comments.** Open an issue in this repository. Seed Machines edits the format; the Charter Package Builder (https://charter.seedmachines.ai) is one tool that produces it.
