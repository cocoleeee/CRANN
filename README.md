# CRANN

CRANN is a web server for finding similar cells across large human single-cell atlases. It uses long-tail-aware approximate nearest neighbor (ANN) search to improve retrieval of rare cell types.

[Open CRANN](https://crann.bioxai.cn/) · [User guide](https://crann.bioxai.cn/guide) · [Browse atlases](https://crann.bioxai.cn/atlases)

## Search modes

- **Built-in Mode** — select cells in a curated atlas and search for similar cells.
- **Direct Mode** — upload a CSV or TSV expression matrix, including gzip and ZIP files.
- **Custom Mode** — upload an H5AD file and select query cells on its UMAP.

Results include retrieved cells on UMAP, cell metadata, marker gene comparisons, and genes upregulated in both query and retrieved cells.

## Run locally

With Docker and Docker Compose installed, run these commands from a terminal:

```sh
git clone https://github.com/cocoleeee/CRANN.git
cd CRANN
docker compose up --build
```

Open [http://localhost:8001](http://localhost:8001). The repository ships source code and website assets. To run searches locally, supply the matching processed reference data, atlas catalog, model, and index under `data/processed/`, `data/catalog/`, and `data/ann/`. The hosted server is ready to use with its curated atlases.

The React frontend is in [`frontend/`](frontend/), the FastAPI backend is in [`backend/`](backend/), and reference preparation scripts are in [`scripts/`](scripts/).

## License

[Apache License 2.0](LICENSE).
