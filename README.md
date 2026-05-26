# Vendor KPI Analyzer

A full-stack web application that uses Azure OpenAI to generate realistic vendor datasets from natural-language prompts, compute KPIs, rank top vendors, and export results as CSV or PowerPoint.

## Architecture

- **Frontend**: Next.js 15 (App Router) + TypeScript + Tailwind CSS v4
- **Backend**: FastAPI + Pydantic v2 + Azure OpenAI SDK
- **Export**: python-pptx for PowerPoint, pandas for CSV

## Quick Start

### Backend

```bash
cd backend
python -m venv .venv

# Windows
.venv\Scripts\activate
# macOS / Linux
source .venv/bin/activate

pip install -r requirements.txt
uvicorn app.main:app --reload --port 8000
```

Copy `.env.example` to `.env` and fill in your Azure OpenAI credentials.

### Frontend

```bash
cd frontend
npm install
npm run dev
```

The frontend runs at `http://localhost:3000` and calls the backend at `http://localhost:8000`.

## How It Works

1. **Enter a business prompt** describing the vendor dataset or KPI assessment you want.
2. **Generate Data** — for assessment workflows, the backend first pulls real KPI data from SEC EDGAR and curated vendor knowledge. For transaction-style prompts, it still synthesizes rows but prioritizes real vendor/KPI reference data where available.
3. **RAG Grounding** — the backend indexes vendor knowledge and evidence sources in ChromaDB and retrieves those facts for KPI computation.
4. **Compute KPIs** — the backend sends the dataset plus retrieved factual context to Azure OpenAI to calculate KPIs and rank vendors.
5. **Export PPT** — generates a 7-slide PowerPoint report with KPI definitions, results, vendor rankings, evidence notes, and source links.

## Sample Prompts

- *"Analyze procurement data for an electronics manufacturer with vendors across Asia-Pacific. Track on-time delivery, defect rates, and cost efficiency. Rank vendors by overall supply-chain reliability."*

- *"Generate sales data for a retail chain with 10 suppliers. Focus on revenue growth, customer satisfaction, and defect rates. Identify the top 5 vendors by balanced scorecard."*

- *"Create logistics data for a pharmaceutical company. Vendors supply raw materials globally. KPIs: lead time, cost variance, quality compliance. Rank vendors by risk-adjusted performance."*

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/generate-data` | Generate dummy vendor dataset via LLM |
| GET | `/download-csv?dataset_id=...` | Download dataset as CSV |
| POST | `/compute-kpis` | Compute KPIs and rank vendors via LLM |
| POST | `/export-ppt` | Export KPI report as PowerPoint |
| GET | `/health` | Health check |

## Project Structure

```
vibeecode/
  backend/
    app/
      main.py          # FastAPI routes + CORS
      llm.py           # Azure OpenAI wrapper with retry/repair
      schemas.py       # Pydantic v2 data contracts
      store.py         # In-memory dataset store
      ppt_export.py    # PowerPoint generation
      csv_export.py    # CSV export
      security.py      # Rate limiter + prompt sanitization
    requirements.txt
    .env / .env.example
  frontend/
    app/
      page.tsx         # Main page
      layout.tsx       # Root layout
      components/      # PromptForm, DataPreview, KpiResults, TopVendors
    lib/
      api.ts           # Backend API client
      types.ts         # TypeScript interfaces
  README.md
```
