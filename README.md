<img src="docs/media/header.webp" width="100%" alt="GRAFT Block Studio. Build a document search test by connecting blocks.">

**Testing a document search usually means writing scripts.** Here you drag blocks onto a canvas, connect them and press run.

[Run it](#run-it) · [Prefer one click? Use GRAFT Studio](https://github.com/Sushruths04/Rag_web_pipeline)

## How it works

<img src="docs/media/how-it-works.webp" width="100%" alt="1. Drag: Choose blocks from the list. 2. Connect: Wire them in the order you want. 3. Validate: The app checks that the wiring makes sense. 4. Run: Watch each step and open its results.">

<img src="studio/core-ui/screenshots/demo-canvas-light.png" width="100%" alt="The canvas: a list of blocks on the left and a connected pipeline in the middle">

## Where it stands

This is a developer preview. **13 of 33 blocks run for real.** The app marks the others as planned. It works in the browser and as a desktop app.

## Run it

You need Python and Node.js. Start the server:

```bash
git clone https://github.com/Sushruths04/Rag_software_stack.git
cd Rag_software_stack
pip install -e . && pip install -r studio/backend/requirements.txt
uvicorn studio.backend.api:app --port 8100
```

In a second terminal, start the canvas and open http://localhost:5190:

```bash
cd Rag_software_stack/studio/core-ui
npm install && npm run dev
```

What every block does: [block guide](studio/core-ui/src/content/BLOCK_GUIDE.md)

<sub><a href="docs/README_previous.md">Earlier version of this page</a></sub>
