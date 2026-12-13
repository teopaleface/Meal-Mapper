## What changed

<!-- One or two sentences. Link the issue with "Closes #123" if there is one. -->

## How you checked it

```text
python scripts/validate_fixture.py
python scripts/validate_artifacts.py
python -m unittest discover -s tests -v
```

<!-- Paste the result. Add smoke_test.py or the frontend build if you touched those parts. -->

## Checklist

- [ ] Answers still come only from the retrieved graph, and generated Cypher stays read-only.
- [ ] Schema or data-contract changes are recorded in `docs/03_DATA_CONTRACT.md` and `docs/08_DECISIONS.md`.
- [ ] No `.env`, password, API key or token is committed.
