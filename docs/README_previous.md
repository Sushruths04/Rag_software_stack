<p align="center"><img src="../docs/banner.svg" alt="GRAFT Block Studio" width="100%"></p>

<p align="center"><img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python"> <img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white" alt="FastAPI"> <img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=white" alt="React"> <img src="https://img.shields.io/badge/Tauri-24C8DB?style=for-the-badge&logo=tauri&logoColor=white" alt="Tauri"></p>

<p align="center">
<img src="../studio/core-ui/screenshots/demo-canvas-light.png" width="95%" alt="The block canvas" title="The block canvas">
<br><sub>The block canvas</sub></p>

## At a glance

```mermaid
flowchart LR
n0["Drag blocks"] --> n1["Wire them"]
n1["Wire them"] --> n2["Validate"]
n2["Validate"] --> n3["Run"]
n3["Run"] --> n4["Inspect results"]
classDef s fill:#eef2ff,stroke:#6366f1,stroke-width:2px,color:#111827
class n0,n1,n2,n3,n4 s
```

**Build RAG ground-truth pipelines by wiring blocks on a canvas, in the browser or as a desktop app.**

## Status

Developer preview. 13 of 33 block types run for real; the rest are marked as planned in the app.

## Run it

```bash
pip install -e . && pip install -r studio/backend/requirements.txt
uvicorn studio.backend.api:app --port 8100
(cd studio/core-ui && npm install && npm run dev)   # http://localhost:5190
```

## Guides

Full block reference: `studio/core-ui/src/content/BLOCK_GUIDE.md`.

## Related

- [Rag_web_pipeline](https://github.com/Sushruths04/Rag_web_pipeline): raw PDF to report, without wiring blocks

---

The earlier, longer notes are kept in [docs/README_original.md](../docs/README_original.md).
