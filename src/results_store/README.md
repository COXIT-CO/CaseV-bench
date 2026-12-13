# `results_store`

The `casev` schema in a Postgres database shared with other benchmarks. Tables are defined in
`models.py`, migrations live in `alembic/`.

- **`casev.runs`** — one run of the raw location-prediction pipeline. `run_id` says which kind:
  `weekly-…` for the weekly CI workflow, `full-…` for a full-dataset run.
- **`casev.run_documents`** — one scored (run, document, IoU threshold) measurement per row.
- **`casev.run_pages`** — one attempted page per row: raw response, cost, tokens and latency.

There is no hand-written `.sql`; every migration is generated from `models.py`.

## Applying a migration

```bash
export CASEV_SERVICE_DATABASE_URL='postgresql://casev:...@.../<database>'
alembic upgrade head
```

The `casev` schema must already exist and be owned by the connecting role.

## Changing the schema

```bash
# edit models.py, then:
alembic revision --autogenerate -m "add the thing"
```

`env.py` limits autogenerate to the `casev` schema, so it never proposes changes to another
benchmark's tables. Read the generated revision before committing it — autogenerate sees
shape, not intent.
