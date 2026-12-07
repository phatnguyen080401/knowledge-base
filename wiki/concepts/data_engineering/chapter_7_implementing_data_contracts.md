---
title: Implementing Data Contracts
tags: [data-engineering, metadata, schema-evolution, compatibility-contracts, ci-cd, postgresql, alembic, github-actions, json-schema]
sources: [raw/processed/chapter_7_implementing_data_contracts.md, "https://data-contract-book.github.io/chapter-7-implementing-data-contracts/"]
created: 2026-12-07 19:33:06
updated: 2026-12-07 21:32:58
---

# Implementing Data Contracts

Chapter 7 of O'Reilly's *Data Contracts: Developing Production Grade Pipelines at Scale* builds a data contract end to end with open-source tools. A JSON spec states what a producer promises about a data asset. Detectors compare that spec with the database's own metadata, and a CI test fails any pull request that would break it. The chapter then walks a backend engineer through a violation to an agreed, additive schema change. It treats the build as a teaching sandbox: the architecture pattern carries over, the tooling does not. The metadata it compares against is the subject of [[concepts/data_governance/metadata_management|Metadata Management]].

## Key Points

### Why Contracts

- **Producers don't see their consumers.** In the scenario, a backend team plans to drop and rebuild `object_images` without knowing data science already trains models on it. The contract surfaces the dependency at pull-request time.
- **Metadata only.** Checks compare schemas and never read rows. That lowers the security barrier for a check spanning several departments and lets CI run against a schema-only database.
- **Violations name a person.** The spec's `owner` says whom the producer should talk to.

### The Four Components

- **Data assets.** Any representation as code that lets metadata be extracted; here, Alembic migrations creating tables in PostgreSQL 17. Docker Compose starts Postgres, waits for its health check, then runs the migration from a Python container. `docker-compose.yml` seeds sample data for the sandbox; `docker-compose.test.yml` builds the schema only, for CI.
- **Contract definition.** One JSON spec per protected asset, treated as the source of truth (details below).
- **Detection.** Three parts: the asset's current state, the specs that exist, and a comparison returning a list of violations.
- **Prevention.** A GitHub Actions `test` job runs a Python `unittest` suite and posts its log as a pull-request comment on failure. The same command runs locally before a push.

### The Contract Spec

- **Six top-level fields:**
  - `spec-version` is the version of the spec *structure*, changed as it evolves (e.g. adding semantic constraints).
  - `name` plus `namespace` form a unique ID; a namespace groups contracts like a folder.
  - `dataAssetResourceName` is the URL of the asset under contract.
  - `doc` says what the contract represents and enforces.
  - `owner` is a person or group, with the contact for violations and change requests.
- **`schema` block.** A JSON Schema (draft 2020-12) document locating the asset by `table_catalog`, `table_schema`, and `table_name`. Each column under `properties` has a `description`, `examples`, and `constraints`: `primaryKey`, `data_type`, precision, `is_nullable`, `is_updatable`.
- **Keys mirror the catalog.** Most location and constraint keys are column names from Postgres's `information_schema.columns`. The authors call this a Postgres convenience: copy the pattern, not the names. A robust spec would also cover application code, other database types, or a real catalog.
- **Nested values multiply complexity.** An array column nests its element type in `array_element`. One level is easy to extract from Postgres; deeper nesting and more source types make detection substantially harder.
- **Baseline or target.** A spec usually snapshots the asset's current state, but it can be written first as the desired state a migration must reach.
- **Build or adopt.** Build only for simple (schema-only) or company-specific needs. Otherwise adopting an existing spec is substantially easier, such as the Open Data Contract Standard (ODCS) under the Linux Foundation, which has a JSON Schema adaptation.

### Detection and Prevention

- **The "data catalog".** `_get_data_catalog.py` is SQL with a Python wrapper that reads Postgres's `information_schema`. The authors call this essentially how catalogs work under the hood, and recommend a dedicated catalog tool once there are several kinds of source.
- **Coverage check.** `contract_coverage_detector.py` left-joins specs to the catalog on `table_catalog`, `table_schema`, and `table_name` with pandas. A contracted table missing from the catalog is a violation.
- **Constraint check.** `contract_violation_detector.py` also joins on `column_name`. It flags contracted columns missing from the catalog, and on matched columns compares 11 fields: primary key, `data_type`, nullability, numeric and datetime precision, maximum character length, updatability, and the array element's type, length, and precisions. A field the spec leaves unset is skipped, except nullability and updatability, which default to YES. `transform_contract_specs_to_catalog_format()` flattens the spec into the catalog's shape.
- **Contract side only.** Both joins start from the specs, so only tables and columns a spec names are checked. A new column on a contracted table, or a table no spec names, passes: additive changes never fail the gate.
- **The gate.** `test_all_contract_assets_present_in_catalog` and `test_data_contracts_against_data_catalog` fail when their detector returns a non-empty list. The job writes the output to `test_output.log` and posts it on the pull request.

### The Violation Workflow

- **Request.** Normalize `object_images`: unnest `additional_images`, rename `primary_image` to `image`, add an `is_primary_image` boolean.
- **Violate locally.** After editing the migration and rebuilding (`alembic downgrade base`, `alembic upgrade head`), the tests report `primary_image` and `additional_images` as defined in the contract but missing from the catalog.
- **Record, then revert.** Pushing makes CI fail with the violation on the pull request, a record for colleagues; `git revert HEAD` undoes it.
- **Ask the owner.** Data science began training on the table a week earlier. They want the normalized shape, which removes their array pre-processing, but need time to migrate.
- **Agree on an additive change.** Keep `object_images`, add `object_images_normalized`, and keep the old table for a one-month transition. This follows the deprecate-then-remove discipline of [[concepts/software_architecture/semantic_versioning|Semantic Versioning (SemVer)]].
- **Contract first.** The new table's spec is written before the table exists. The tests fail on the missing asset and its four columns until the migration's `upgrade()` and `downgrade()` create and drop it. Then local and CI checks pass, and the change goes to review.

### Build, Adopt, or Buy

- Most companies are neither fully open-source nor on one database.
- Beyond a few contracts, lifecycle management gets complex. Each component deserves a build-versus-open-source-versus-buy decision.

## Related Concepts

- [[concepts/data_governance/metadata_management|Metadata Management]] — the catalog and `information_schema` metadata detection reads; the spec is a data dictionary entry with an enforcement path
- [[concepts/data_governance/data_quality|Data Quality]] — contracts stop upstream schema changes from becoming downstream quality defects
- [[concepts/data_governance/data_stewardship|Data Stewardship]] — the accountability the spec's `owner` field encodes
- [[concepts/software_architecture/semantic_versioning|Semantic Versioning (SemVer)]] — the deprecate-then-remove discipline behind the parallel-table decision, and the form of `spec-version`
- [[concepts/devops/docker/docker|Docker]] — the Compose services that give CI a schema-only database to check against

## References

- [Open Data Contract Standard](https://github.com/bitol-io/open-data-contract-standard) — the open spec the authors recommend over building your own
