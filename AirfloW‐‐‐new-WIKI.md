# Airflow RAG Pipeline Wiki

This wiki documents how the local PDF ingestion pipeline was run, how `mohan.pdf`
was uploaded, and how the generated chunks were inspected in PostgreSQL.

## Project Summary

This project ingests PDF files for a RAG system.

Flow:

```text
PDF upload
-> FastAPI stores the PDF
-> PostgreSQL stores document metadata
-> Airflow DAG picks up pending documents
-> PDF text is extracted
-> text is split into chunks
-> chunks are stored in PostgreSQL
```

Main services:

```text
FastAPI ingestion service : http://localhost:8000
Airflow UI                : http://localhost:8080
PostgreSQL                : localhost:5432
```

Airflow login:

```text
username: admin
password: admin
```

## Start The Project

Go to the Airflow project folder:

```bash
cd /home/dsal/AIR/airflow_rag_pipeline/airflow_project
```

Build and start all containers:

```bash
docker compose up --build -d
```

Check running containers:

```bash
docker compose ps
```

Expected services:

```text
postgres
ingestion-service
airflow-init
airflow-scheduler
airflow-webserver
```

After `airflow-init` finishes, the running services should include:

```text
postgres
ingestion-service
airflow-scheduler
airflow-webserver
```

## Fix Applied

The original `airflow-init` command failed because `airflow users create` was split
across multiple shell lines without continuations.

Fixed command in `airflow_project/docker-compose.yml`:

```yaml
command: >
  bash -c "
    airflow db migrate &&
    airflow users create --username admin --firstname Admin --lastname User --role Admin --email admin@example.com --password admin
  "
```

The obsolete Compose `version` key was also removed.

## Health Checks

Check FastAPI health:

```bash
curl -s http://localhost:8000/health
```

Expected output:

```json
{"status":"ok"}
```

Check Airflow health:

```bash
curl -s http://localhost:8080/health
```

Expected result includes:

```text
metadatabase: healthy
scheduler: healthy
```

## Verify Airflow DAG

List loaded DAGs:

```bash
cd /home/dsal/AIR/airflow_rag_pipeline/airflow_project

docker compose exec -T airflow-scheduler airflow dags list
```

Expected DAG:

```text
ingest_documents_dag
```

Check recent DAG runs:

```bash
docker compose exec -T airflow-scheduler airflow dags list-runs -d ingest_documents_dag
```

## Upload A PDF

Go to the project root:

```bash
cd /home/dsal/AIR/airflow_rag_pipeline
```

Find PDFs in the project:

```bash
rg --files -g '*.pdf'
```

Upload `mohan.pdf`:

```bash
curl -s -X POST http://localhost:8000/documents \
  -F file=@mohan.pdf
```

The upload created:

```text
document id: 1
filename: mohan.pdf
status: PENDING
```

Example response:

```json
{
  "id": 1,
  "filename": "mohan.pdf",
  "file_path": "/tmp/ml_orchestration/uploads/1780472222.891884_mohan.pdf",
  "content_hash": "4d57b529efdb1f0f4dace481d2be0e2e0bc6af70b1fe2a8082a253c0263c67bd",
  "file_size": 409558,
  "mime_type": "application/pdf",
  "status": "PENDING"
}
```

## Check Document Status

Check document ID `1`:

```bash
curl -s http://localhost:8000/documents/1
```

After Airflow processes it, expected status:

```json
"status": "COMPLETED"
```

For `mohan.pdf`, the final result was:

```text
document id: 1
status: COMPLETED
chunks created: 13
```

## PostgreSQL Access

Open PostgreSQL shell:

```bash
cd /home/dsal/AIR/airflow_rag_pipeline/airflow_project

docker compose exec postgres psql -U mlops -d ml_orchestration
```

Exit PostgreSQL:

```sql
\q
```

## Check Documents And Chunk Count

Run directly from terminal:

```bash
docker compose exec postgres psql -U mlops -d ml_orchestration \
  -c "SELECT id, filename, status FROM documents; SELECT COUNT(*) AS chunks FROM chunks;"
```

Result for `mohan.pdf`:

```text
id | filename  | status
---+-----------+----------
1  | mohan.pdf | COMPLETED

chunks
------
13
```

## List Chunks

Show chunk metadata:

```bash
docker compose exec postgres psql -U mlops -d ml_orchestration \
  -c "SELECT id, document_id, chunk_index, token_count, page_number FROM chunks ORDER BY chunk_index;"
```

Result:

```text
13 chunks were created.
Most chunks have token_count = 512.
The final chunk has token_count = 286.
```

Note: in this project, `token_count` is currently a word-count estimate:

```python
token_count = len(chunk_text_val.split())
```

It is not an exact LLM tokenizer count.

## Preview Chunk Text

Show short previews of all chunks:

```bash
docker compose exec postgres psql -U mlops -d ml_orchestration \
  -c "SELECT id, chunk_index, LEFT(text, 800) AS preview FROM chunks WHERE document_id = 1 ORDER BY chunk_index;"
```

Show shorter previews:

```bash
docker compose exec postgres psql -U mlops -d ml_orchestration \
  -c "SELECT id, chunk_index, LEFT(text, 200) AS preview FROM chunks WHERE document_id = 1 ORDER BY chunk_index;"
```

Show full text for one chunk:

```bash
docker compose exec postgres psql -U mlops -d ml_orchestration \
  -c "SELECT chunk_index, text FROM chunks WHERE document_id = 1 AND chunk_index = 1;"
```

## View Table-Like Data Stored In Chunks

The current parser uses plain PDF text extraction. Tables are not stored as real
rows and columns. They are flattened into chunk text.

Example query to find the Naive RAG failure modes table:

```bash
docker compose exec -T postgres psql -U mlops -d ml_orchestration -A -t \
  -c "SELECT chunk_index, text FROM chunks WHERE document_id = 1 AND text ILIKE '%Failure mode in Naive RAG%';"
```

This table was stored in `chunk_index = 1`.

Flattened content:

```text
Failure mode in Naive RAG | Where it breaks | Technique that fixes it

User asks in different words than the document uses
-> Cosine similarity misses the relevant chunk
-> HyDE

Top-k by cosine similarity returns irrelevant chunks
-> LLM answers from bad context
-> Advanced RAG reranking

Answer spans multiple documents or sections
-> Single chunk retrieval misses the full picture
-> Parent-child RAG

Query contains exact product codes or names
-> Semantic search misses exact term matches
-> Hybrid search

Answer requires understanding relationships between entities
-> Flat chunk retrieval cannot connect dots
-> Graph RAG

Retrieved context is poor but LLM answers anyway
-> Confident wrong answer
-> Self-RAG and CRAG

Different question types need different retrieval strategies
-> One pipeline cannot optimally handle all query types
-> Modular RAG
```

## Count Table-Like Sections

Because tables are flattened, the database cannot give an exact table count.
From the extracted chunk text, about 18 table-like sections were visible:

```text
1. Evidence / accuracy numbers
2. Three Phases of RAG Evolution
3. Naive RAG failure modes
4. Naive RAG exact flow
5. Naive RAG database components
6. Advanced RAG query rewriting methods
7. Reranker details
8. Modular RAG core modules
9. Modular RAG framework support
10. HyDE step-by-step flow
11. Parent-child two-database architecture
12. Parent-child retrieval flow
13. Hybrid search comparison: vector vs BM25
14. Graph RAG two databases
15. When Graph RAG is needed / not needed
16. Self-RAG special tokens
17. CRAG corrective actions / research evidence
18. Complete matrix + build sequence + final summary tables
```

## Scheduler Logs

Check recent Airflow scheduler logs:

```bash
cd /home/dsal/AIR/airflow_rag_pipeline/airflow_project

docker compose logs --tail=80 airflow-scheduler
```

Check init logs if Airflow startup fails:

```bash
docker compose logs airflow-init
```

## Useful URLs

FastAPI docs:

```text
http://localhost:8000/docs
```

FastAPI health:

```text
http://localhost:8000/health
```

Airflow UI:

```text
http://localhost:8080
```

Airflow credentials:

```text
admin / admin
```

## Stop The Project

Stop containers:

```bash
cd /home/dsal/AIR/airflow_rag_pipeline/airflow_project

docker compose down
```

Stop and remove volumes:

```bash
docker compose down -v
```

Warning: `docker compose down -v` removes PostgreSQL data and uploaded files stored
in Docker volumes.

## RAG Next Step

The current project completes:

```text
PDF -> text extraction -> chunks stored in PostgreSQL
```

To make it a full RAG system, add:

```text
chunk embeddings
vector storage or pgvector
similarity search
LLM answer endpoint
```

Recommended improvement for table-heavy PDFs:

```text
Replace plain pypdf extraction with pdfplumber or unstructured
Store tables as structured row/column text or JSON
Generate embeddings for both normal chunks and table chunks
```