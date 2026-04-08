# RAG Systems: From Retrieval to Production — Companion materials

Technical readers asked for **practical artifacts**, not another definitions-only README.

This folder is meant to be published as a **public GitHub repository** alongside the paperback/eBook. Topics map to the book’s chapter spine:

| Area | Suggested folder | Book anchor |
|------|------------------|-------------|
| Ingestion / chunking sketches | `examples/ingestion/` | Ch. 4 |
| Embedding / retrieval experiments | `examples/retrieval/` | Ch. 5–7 |
| Context assembly / prompts | `examples/prompting/` | Ch. 9–10 |
| Evaluation harness ideas | `examples/evaluation/` | Ch. 11 |
| Deployment / ops checklists | `checklists/` | Ch. 14–15 |

## What to expect

- **Runnable**: small, boring Python that you can adapt to your stack (no vendor lock-in).
- **Opinionated defaults**: production-minded constraints (citations, empty-retrieval behavior, basic metrics).
- **No parallel book**: this repo is a **lab**, not a second manuscript.

## Author setup

1. Create a new public repository (e.g. `rag-systems-from-retrieval-to-production`).
2. Copy the contents of `companion_github/` into the repo root (or make this folder the repo root).
3. Put the **HTTPS clone URL** in the book project file `COMPANION_REPO_URL.txt` (one line).
4. Re-run `python build_kdp_publication.py` so the interior PDF and `KDP_METADATA.*` pick up the link for Amazon.

## License

Use the same licensing posture as your book’s interior code snippets; if unsure, default to MIT for example code and keep book prose copyrighted separately.
