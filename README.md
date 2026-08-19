# Helpdesk PII Anonymizer + AI Ticket Triage

Two Jupyter notebooks that turn a MySQL helpdesk archive into an anonymized,
searchable corpus, and prototype an LLM-based first-pass triage for new tickets.

## What it does

### 1. `anonymize.ipynb` — local PII redaction

1. Connects to a MySQL helpdesk database and fetches messages from a target year onward
2. Groups messages by conversation thread, sorted chronologically
3. Strips HTML tags and decodes entities from each message
4. Sends each message individually to a **local Ollama model** for PII redaction —
   no message content ever leaves the machine
5. Writes one plaintext file per thread to `support_tickets/<yy-mm>/<thread_id>.txt`

**Redacted data types:** email addresses, login names, passwords, phone numbers,
full names, and IP addresses — replaced with tokens like `[EMAIL]`, `[LOGIN]`,
`[PASSWORD]`, etc.

### 2. `sort_tickets.ipynb` — retrieval + classification prototype

1. Indexes the anonymized ticket corpus and a folder of product documentation (PDFs)
   into a single ChromaDB collection, chunked and embedded with
   `intfloat/multilingual-e5-large`
2. Runs hybrid (MMR + similarity) retrieval over both sources for a new ticket
3. Sends the ticket text plus retrieved context to an LLM (OpenAI or DeepSeek,
   swappable backend) to classify the ticket, draft a programmer task or a
   customer-facing reply, and flag whether it needs clarification
4. Includes a small evaluation harness to compare backends side by side and
   manually grade results

## Stack

| Tool | Role |
|---|---|
| Python 3.12 | Runtime |
| [uv](https://github.com/astral-sh/uv) | Dependency & env management |
| Jupyter Notebook | Interactive pipeline |
| PyMySQL | MySQL connector |
| [Ollama](https://ollama.com) | Local LLM inference (redaction) |
| ChromaDB + LangChain | Vector store & retrieval |
| sentence-transformers | Embeddings |
| OpenAI / DeepSeek APIs | Ticket classification |
| python-dotenv | Credentials from `.env` |

## Requirements

- Python 3.12+
- [uv](https://docs.astral.sh/uv/getting-started/installation/)
- [Ollama](https://ollama.com/download) running locally with a model pulled, e.g.:
  ```bash
  ollama pull gemma3:12b
  ```
- MySQL database access (for `anonymize.ipynb`)
- OpenAI and/or DeepSeek API keys (for `sort_tickets.ipynb`)

## Setup

```bash
git clone https://github.com/vchekos163/support.git
cd support
uv sync
```

Copy `.env.example` to `.env` and fill in your values:

```bash
cp .env.example .env
```

## Usage

Select `.venv` as the Jupyter kernel.

- **`anonymize.ipynb`** — run top to bottom to pull threads from MySQL, redact
  PII locally, and populate `support_tickets/`.
- **`sort_tickets.ipynb`** — run top to bottom to index `support_tickets/` and
  `docs/` into Chroma, then classify tickets against your own test set (edit
  `TEST_TICKETS` with your own thread IDs).

Neither `support_tickets/`, `docs/`, nor `chroma_db/` are committed — this repo
ships code only; point it at your own data.

## Database schema (`anonymize.ipynb`)

```sql
messages (
  message_id  INT PRIMARY KEY,
  thread_id   INT,
  message     TEXT,
  created     DATETIME,
  updated     DATETIME
)
threads (
  thread_id   INT PRIMARY KEY,
  created     DATETIME,
  updated     DATETIME
)
```

## Privacy

PII redaction runs **fully locally** via Ollama — no ticket content is sent to
an external API during anonymization. The classification step in
`sort_tickets.ipynb` does call external LLM APIs (OpenAI/DeepSeek), but only
on already-anonymized text.
