# Notebooks

`foodgraph_demo.ipynb` runs the same pipeline as the web app, step by step: contract checks, grounded search, read-only Text2Cypher, audit, the Evidence Agent, the benchmark and the recipe graph. It expects an imported `foodgraph` database. Run it with `FOODGRAPH_OFFLINE=1` to use the committed fallbacks instead of a model server.
