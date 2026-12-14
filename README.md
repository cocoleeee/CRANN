# CRANN

CRANN is a web server for retrieving similar single cells from reference atlases and comparing their gene expression.

The React frontend is in `frontend/`, the FastAPI backend is in `backend/`, and the HNSW extension required by the backend is in `vendor/wip/`.

## Run locally

From the repository root, run `docker compose up --build` and open `http://localhost:8001`.

The source distribution excludes atlas matrices, generated atlas statistics and UMAP assets, model files, search indexes, and downloadable example datasets. To enable retrieval with an existing index, mount its matching `data/processed/`, `data/catalog/`, and `data/ann/` directories under `data/`. Reference-building and export scripts are in `scripts/`. Example datasets are optional and can be supplied separately under `frontend/public/assets/` before building.

The project is available under the [Apache License 2.0](LICENSE).
