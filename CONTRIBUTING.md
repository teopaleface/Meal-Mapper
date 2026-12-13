# Contributing to Meal Mapper

Bug reports, data fixes, model reports and pull requests are welcome.

## Before you start

- For a bug, open an issue with the steps, what you expected and what you saw.
- For a larger change, such as a new data source, a schema change or a new
  workspace, open an issue first so we can agree on the approach before you
  write code.
- Issues labelled `good first issue` are small and self-contained.
- Questions and ideas go to
  [Discussions](https://github.com/teopaleface/Meal-Mapper/discussions).

## Set up

Follow the [quick start](README.md#quick-start-with-docker) for the Docker
stack, or [run without Docker](README.md#run-without-docker) for a local Python
and Neo4j setup that is easier to debug.

## Checks before a pull request

```bash
python scripts/validate_fixture.py
python scripts/validate_artifacts.py
python -m unittest discover -s tests -v
```

CI runs these three on every pull request. Depending on what you changed, also
run:

- `python scripts/smoke_test.py` for graph or retrieval changes (needs the
  local `foodgraph` database);
- `python scripts/import_graph.py` twice for importer changes, and show that
  the node and relationship counts do not change on the second run;
- `cd frontend && npm run typecheck && npm run build` for frontend changes;
- `python scripts/preflight.py --include-notebook` for notebook changes.

## Rules every change keeps

- Answers come only from the retrieved graph. A change must not let a model
  state a product, allergen or nutrition fact that the returned subgraph does
  not contain.
- Generated Cypher stays visible to the user and read-only.
- A missing allergen declaration is never presented as proof of absence.
- Schema or data-contract changes are recorded in `docs/03_DATA_CONTRACT.md`
  and `docs/08_DECISIONS.md` in the same pull request.
- Data keeps its license and attribution (see `NOTICE.md`).
- Never commit `.env`, passwords, API keys, tokens or notebook output that
  contains them. CI fails on anything that looks like a key.

The full list is in [docs/18_PRODUCT_INVARIANTS.md](docs/18_PRODUCT_INVARIANTS.md).

## Pull requests

1. Fork the repository and branch from `main`.
2. Keep one change per pull request, with a short description of what changed
   and why. Link the issue with `Closes #123`.
3. Paste the output of the checks you ran.
4. Pull requests are squash-merged once CI passes and a maintainer approves.
