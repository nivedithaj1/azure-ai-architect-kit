# Chunking experiment

## Setup

The Python stub profile used the 9 sample documents and 27-question golden set.
The in-memory retriever and hashing embedder ran locally with `TOP_K=4` and
`MIN_RETRIEVAL_SCORE=0.2`. Each run built a fresh in-memory index; no Azure
services were used. Hit rate and MRR are calculated over the 24 answerable questions.

| CHUNK_MAX_CHARS | CHUNK_OVERLAP | Chunks | Hit rate | MRR | Keyword coverage |
|---:|---:|---:|---:|---:|---:|
| 100 | 20 | 48 | 0.958 | 0.938 | 0.792 |
| 200 | 25 | 47 | 0.958 | 0.938 | 0.812 |
| 400 | 50 | 47 | 0.958 | 0.938 | 0.812 |
| 800 | 100 | 47 | 0.958 | 0.938 | 0.812 |
| 1200 (default) | 150 (default) | 47 | 0.958 | 0.938 | 0.812 |
| 2000 | 250 | 47 | 0.958 | 0.938 | 0.812 |

## Recommendation

Keep the 1200/150 default: it matches the best observed scores and preserves
existing behavior. These results do not prove it is optimal. Headings define
section boundaries and paragraphs are not split, so most sample sections remain
the same at these settings. The smallest setting made one extra chunk and had
lower keyword coverage. Use a larger, more varied golden set and real embeddings
and models before choosing production settings.

The size is a target for section bodies, not a hard maximum: a single paragraph
or copied overlap can exceed it, and the section heading is added afterwards.
Overlap applies only when a section is split. Changing both settings together
does not isolate the effect of overlap.

## Reproduce

From the repository root in PowerShell, use the Python environment with the
project dependencies installed:

```powershell
$env:PYTHONPATH = "src"
$env:LLM_PROVIDER = "stub"
$env:SEARCH_PROVIDER = "memory"
$env:DEPLOYMENT_PROFILE = "stub"
$env:MIN_RETRIEVAL_SCORE = "0.2"
$env:TOP_K = "4"
$env:EMBEDDING_DIMENSIONS = "256"
$env:DATA_DIR = "data/docs"
$env:CHUNK_MAX_CHARS = "400"
$env:CHUNK_OVERLAP = "50"
python -m fernhollow.ingest
python -m fernhollow.evaluation
```

Repeat with each pair in the table. The first command prints the chunk count;
the second creates a separate fresh in-memory index and prints the metrics.
For persistent Qdrant or Azure AI Search indexes, use a fresh index or rebuild it
before comparing settings: upserts do not remove obsolete chunks.
