# CRANN

CRANN is a web server for finding similar cells across curated human single-cell atlases. It uses long-tail-aware approximate nearest neighbor (ANN) search to improve retrieval of rare cell types.

[Open CRANN](https://crann.bioxai.cn/) · [User guide](https://crann.bioxai.cn/guide) · [Browse atlases](https://crann.bioxai.cn/atlases)

## Search modes

- **Built-in Mode** starts with cells selected from a curated atlas.
- **Direct Mode** searches an uploaded CSV or TSV expression matrix. Gzip and ZIP files are supported.
- **Custom Mode** lets you select query cells on the UMAP of an uploaded H5AD file.

Inspect retrieved cells on UMAP, browse their metadata, compare marker genes against a reference background, and identify genes upregulated in both the query and retrieved cells.

## Source code

[React frontend](frontend/) · [FastAPI backend](backend/) · [Reference preparation scripts](scripts/)

## License

[Apache License 2.0](LICENSE)
