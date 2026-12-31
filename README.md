# Qdrant Search Tuning Series

Six Google Colab notebooks on tuning search in [Qdrant](https://qdrant.tech). Each one takes a page of the [Qdrant documentation](https://qdrant.tech/documentation/) and tests its advice on public data.

| # | Notebook | Description | Link |
|---|---|---|---|
| 1 | **Hybrid Search** | Combines dense vector search with BM25 keyword search and measures whether the second retriever is worth its cost. | [Open in Colab](https://bit.ly/4khNABQ) |
| 2 | **Before Tuning a Collection** | Breaks a healthy collection one setting at a time to show what each fault looks like, then checks how many labeled queries you need to trust a gain. | [Open in Colab](https://bit.ly/4Dyzbds) |
| 3 | **Candidate Depth** | Changes prefetch `limit`, `hnsw_ef` and quantization separately to find how many candidates are enough. | [Open in Colab](https://bit.ly/49ITo2q) |
| 4 | **Tune Hybrid Search** | Tunes the fusion method, then `k`, then the weights, on two datasets. | [Open in Colab](https://bit.ly/4DIfMqu) |
| 5 | **When a Reranker Is Worth It** | Compares a cross-encoder reranker with default and tuned fusion on queries that were not used for tuning. | [Open in Colab](https://bit.ly/4Bc8CZF) |
| 6 | **When a Collection Outgrows RAM** | Measures how much quality compression loses, how much rescoring recovers, and how many bytes are read from disk. | [Open in Colab](https://bit.ly/4C2a8O9) |

## How to run

1. Open a notebook from the table.
2. Choose **Runtime > Run all**. The default CPU runtime is enough.

You need a Google account to run cells in Colab. You don't need a Qdrant account, an API key or Docker, because each notebook downloads Qdrant and runs it inside the Colab runtime. Allow several minutes for the first run, since creating the embeddings is the slow step.

## Versions and data

- Qdrant server 1.21.0, `qdrant-client` 1.21.0, `fastembed` 0.10.0
- Datasets: [SciFact](https://huggingface.co/datasets/BeIR/scifact), [NFCorpus](https://huggingface.co/datasets/BeIR/nfcorpus) and [DBpedia OpenAI embeddings](https://huggingface.co/datasets/Qdrant/dbpedia-entities-openai3-text-embedding-3-large-1536-1M). Check each dataset's license before reusing it.
