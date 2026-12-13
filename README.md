# Meal Mapper

[![CI](https://github.com/teopaleface/Meal-Mapper/actions/workflows/ci.yml/badge.svg)](https://github.com/teopaleface/Meal-Mapper/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/code-MIT-blue.svg)](LICENSE)
[![Data: ODbL](https://img.shields.io/badge/data-ODbL%20%7C%20CC%20BY--SA-lightgrey.svg)](NOTICE.md)
[![Release](https://img.shields.io/github/v/release/teopaleface/Meal-Mapper)](https://github.com/teopaleface/Meal-Mapper/releases)

Meal Mapper answers questions about packaged food from a knowledge graph and
shows where every claim comes from. It loads a snapshot of
[Open Food Facts](https://world.openfoodfacts.org/) into Neo4j, finds products
with hybrid vector and full-text search, writes read-only Cypher for
structured questions, and links each allergen, ingredient or Nutri-Score claim
to the label field it was read from and the time it was captured.

![Meal Mapper answering a question with the graph path and sources](docs/media/meal-mapper-ask.png)

Everything runs on your machine. One Docker command starts Neo4j, the API and
the web app. The model can be any OpenAI-compatible server, such as Ollama or
LM Studio, and an offline mode works with no model at all.

## What you can do

- **Ask in plain language.** "Find breakfast spreads like a hazelnut spread
  without palm oil, show allergens and Nutri-Score" returns the matching
  products, the graph path behind the answer and the Open Food Facts record
  for each fact. The answer is built only from the retrieved subgraph.
- **Query Lab.** The model writes a Cypher query. Meal Mapper rejects anything
  that is not read-only or uses labels outside the schema, runs `EXPLAIN`, then
  executes it in a read transaction. You see the query and the rows.
- **Evidence and audit.** Pick a product and an allergen and get the chain
  `Product -> Allergen -> Fact -> Source` with capture time and confidence, or
  a "withheld" result with the reason. A missing declaration is never reported
  as proof that the allergen is absent.
- **Conversations.** An agent that may call only three tools (search, query,
  audit) under a fixed turn and tool budget. Its visible answer is rendered
  from audited tool results, not from free model text.
- **Recipe Studio.** Compose recipes from mapped products, scale servings and
  get label-based nutrition. Quantities and nutrition are calculated, never
  generated. 320 English Wikibooks Cookbook recipes are searchable as
  attributed references.
- **Quality checks.** A 32-case benchmark covering retrieval, structured
  queries, unsafe-query rejection, provenance audits and agent runs, with
  per-case results and reproducibility hashes.
- **Voice (optional).** Hands-free conversations through ElevenLabs. The API
  key stays on the server and raw audio is not stored.

## Quick start with Docker

You need Docker with about 2 GB of free memory.

```bash
git clone https://github.com/teopaleface/Meal-Mapper.git
cd Meal-Mapper
FOODGRAPH_OFFLINE=1 docker compose up --build -d
```

Open <http://127.0.0.1:5173> and sign in with `admin` / `admin`. This demo
account exists only in the localhost Docker stack. The first start builds the
images and imports the snapshot, which takes a few minutes. Offline mode uses
the committed product embeddings and reviewed query fallbacks, so it needs no
model server.

### Use a local model

Start an OpenAI-compatible server on your machine and point Meal Mapper at it.
With [Ollama](https://ollama.com/):

```bash
ollama pull nomic-embed-text
ollama pull gpt-oss:20b

LLM_ENDPOINT_DOCKER=http://host.docker.internal:11434/v1 \
LLM_MODEL=gpt-oss:20b \
FOODGRAPH_QUERY_MODEL=gpt-oss:20b \
FOODGRAPH_AGENT_MODEL=gpt-oss:20b \
docker compose up -d
```

Without these variables the stack expects LM Studio on port 1234 serving
`gemma4:4b`. The embedding model must be `nomic-embed-text` (768 dimensions),
because the committed product vectors were made with it.

Stop the stack with `docker compose down`. Add `--volumes` to delete the
imported graph. The stack listens only on localhost: 5173 (web), 8000 (API),
7476 (Neo4j Browser) and 7690 (Bolt).

The Docker stack uses the Neo4j Enterprise image and accepts its evaluation
license, because the vector `SEARCH` clause and the dedicated `foodgraph`
database need it. Support for Community Edition is an
[open issue](https://github.com/teopaleface/Meal-Mapper/issues?q=is%3Aissue+is%3Aopen+community+edition).

## Run without Docker

Install Neo4j Desktop 2.2.1 with an Enterprise Developer instance on Neo4j
2026.06.x (Cypher 25), start it, and create the database from the `system`
database:

```cypher
CREATE DATABASE foodgraph IF NOT EXISTS;
```

Then, from the repository root:

```bash
conda env create -f environment.yml
conda activate environment
python -m pip install -e .
cp .env.example .env          # set NEO4J_PASSWORD and your model endpoint
python scripts/validate_fixture.py
python scripts/import_graph.py
python scripts/import_embeddings.py
python scripts/import_recipe_network.py
python scripts/import_usda_pantry.py

cd frontend && npm ci && cd ..
python scripts/run_web_demo.py            # add --offline to run without a model
```

`run_web_demo.py` starts the API and the web app on localhost and stops both
on `Ctrl+C`. The same pipeline also runs as a notebook:
`jupyter notebook notebooks/foodgraph_demo.ipynb`. The frontend uses Node
22.22.3 (`.nvmrc`).

## Try these questions

1. "Find breakfast products similar to a chocolate-hazelnut spread with no
   declared palm-oil marker in this snapshot; show allergens, brand,
   Nutri-Score, and evidence."
2. In Query Lab: "Which brands have at least two products with Nutri-Score A
   or B and no declared palm-oil marker in this snapshot?"
3. In Evidence and audit: "How do we know that this product declares this
   allergen, and when was that information captured?"
4. In Conversations, after an answer: "Show the source", "Which of them
   declare milk?" or "Compare the first two."
5. In Recipe Studio: compose the chocolate apple oat bowl, exclude declared
   soybeans, then check per-serving nutrition and sources.

## How it works

```mermaid
flowchart LR
    F["Committed snapshot + manifest"] --> V["Validate contract and SHA-256"]
    V --> I["Idempotent importer"]
    I --> N["Neo4j: foodgraph"]
    Q["Question"] --> E["Embedding + full-text, or Text2Cypher"]
    E --> N
    N --> C["Retrieved subgraph + provenance"]
    C --> O["Grounded answer with sources"]
```

The committed snapshot is the source of truth and Neo4j is a reproducible
projection of it. There are three query paths. GraphRAG fuses vector and
full-text candidates and then walks an allowlisted part of the graph.
Text2Cypher generates a query, validates it as read-only and runs it in a read
transaction. Audit is plain Cypher over `Product -> Fact -> Source/Agent`.
Details are in [Architecture](docs/02_ARCHITECTURE.md) and the
[data contract](docs/03_DATA_CONTRACT.md).

## Data

| Source | What is included | License |
|---|---|---|
| Open Food Facts | 130 products and 7,490 label facts, captured 2026-07-21, SHA-256 pinned | ODbL / DbCL |
| Open Food Facts taxonomy | 244 ingredient taxonomy entries | ODbL |
| English Wikibooks Cookbook | 320 recipes, each with its revision URL | CC BY-SA 4.0 |
| Wikimedia Commons | 70 recipe images, license recorded per file | per file |
| USDA FoodData Central | 733 pantry ingredients | public domain |

After import the graph holds 11,209 nodes and 40,643 relationships. Product
facts are crowdsourced label data. Meal Mapper is not dietary, allergy or
medical advice; check the physical label. Attribution details are in
[NOTICE.md](NOTICE.md).

## Benchmark

The reference run passes 32 of 32 cases with evaluator v4, using `gemma4:4b`
for queries and `nomic-embed-text` for embeddings. The full report, with
per-case results and hashes, is in
[docs/11_EVALUATION_REPORT.md](docs/11_EVALUATION_REPORT.md). Regenerate it
with:

```bash
python scripts/run_competition_evaluation.py
```

Other models can score differently, especially on Text2Cypher. Reports for
other models are welcome as issues or pull requests.

## Development

```bash
python scripts/validate_fixture.py
python scripts/validate_artifacts.py
python -m unittest discover -s tests -v
cd frontend && npm run typecheck && npm run build
```

CI runs the first three on every pull request. With a local `foodgraph`
database, `python scripts/preflight.py --include-notebook` runs every local
check, including the offline notebook. See [CONTRIBUTING.md](CONTRIBUTING.md)
before opening a pull request.

## Documentation

- [Architecture](docs/02_ARCHITECTURE.md)
- [Data contract](docs/03_DATA_CONTRACT.md)
- [Web app guide](docs/12_FRONTEND_WORKBENCH.md)
- [Test plan](docs/05_TEST_PLAN.md)
- [Decision log](docs/08_DECISIONS.md)
- [Product invariants](docs/18_PRODUCT_INVARIANTS.md)
- [Evaluation report](docs/11_EVALUATION_REPORT.md)
- [All documents](docs/README.md), including the original project planning notes

## Project status

Meal Mapper started in July 2026 as a university agentic-AI project under the
name FoodGraph, which is still the name of the Python package. Version 1.0.0 is
the first public release. Planned work is tracked in
[issues](https://github.com/teopaleface/Meal-Mapper/issues), and the ones
marked
[good first issue](https://github.com/teopaleface/Meal-Mapper/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22)
are a good place to start. Questions go to
[Discussions](https://github.com/teopaleface/Meal-Mapper/discussions) and
security reports to [SECURITY.md](SECURITY.md).

## License

The code and documentation are MIT licensed. The data keeps its own licenses,
listed in [NOTICE.md](NOTICE.md).
