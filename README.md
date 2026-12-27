# ScribeAI Workspace

Chat with your PDFs and notes, get answers that cite the page they came from, and quiz yourself on the material.

## Features
- Upload PDF, TXT or Markdown files (up to 15 MB)
- Ask questions and click a `[Page N]` citation to jump to the highlighted passage
- Generate a 5-question multiple-choice quiz from a document
- Documents persist in Supabase; a demo mode runs when the API is unreachable

## Architecture

```mermaid
flowchart LR
  UI[React frontend] --> API[Node.js + Express]
  API -->|extract, chunk, embed| G[Gemini API]
  API --> DB[(Supabase + pgvector)]
  DB -->|top 5 chunks| API
```

| Layer | Technology |
|---|---|
| Frontend | React 18, Tailwind CSS, Lucide (single HTML file via CDN) |
| API | Node.js, Express, multer, pdf-parse |
| Vector store | Supabase Postgres with pgvector |
| Models | `gemini-embedding-001` (768 dimensions), `gemini-3.5-flash-lite` |

## How the RAG pipeline works
1. **Ingest:** text is extracted page by page, so each page keeps its number.
2. **Chunk:** pages are split into 800-character chunks with 150 characters of overlap. Chunks never cross a page boundary.
3. **Embed and store:** each chunk is embedded and saved with its `page_number`.
4. **Retrieve:** the question is embedded and a SQL function returns the 5 closest chunks by cosine similarity within the selected document.
5. **Generate:** Gemini is instructed to answer only from those chunks and cite pages inline.
6. **Cite:** the API keeps citations whose page was among the retrieved chunks, and the UI highlights the matching passage.

Grounding reduces unsupported answers but does not guarantee accuracy, so check the cited page.

## Run locally
1. Run `backend/supabase_schema.sql` in the Supabase SQL editor.
2. Create `backend/.env`:
   ```
   PORT=5000
   SUPABASE_URL=
   SUPABASE_SERVICE_ROLE_KEY=
   GEMINI_API_KEY=
   ```
3. `cd backend && npm install && npm start`
4. Open `frontend/index.html`.

## Deploy
**Render (API):** create a Web Service with root directory `backend`, build command `npm install`, start command `npm start`. Add the three keys as environment variables; Render supplies `PORT`.

**Netlify (frontend):** set `PROD_API_URL` in `frontend/index.html` to your Render URL plus `/api`, then deploy with publish directory `frontend` and no build command.

## Known limitations and next steps
- No authentication or rate limiting: all visitors share one document library
- Scanned PDFs need OCR
- JSX is compiled in the browser; a Vite build would load faster
