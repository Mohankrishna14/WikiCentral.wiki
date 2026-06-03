```
  cd /home/dsal/AIR/airflow_rag_pipeline
```
  **Start the system:**
```
  cd airflow_project
  docker compose up --build -d
```
  **Check services:**
```
  docker compose ps
```
  **Upload your PDF:**
```
  cd /home/dsal/AIR/airflow_rag_pipeline
  curl -X POST http://localhost:8000/documents \
    -F "file=@mohan.pdf"
```
  **Check document status:**
```
  curl http://localhost:8000/documents/1
```
  **Check chunks in database:**
```
  cd /home/dsal/AIR/airflow_rag_pipeline/airflow_project
  docker compose exec postgres psql -U mlops -d ml_orchestration \
    -c "SELECT id, filename, status FROM documents; SELECT COUNT(*) FROM chunks;"
```
  **Open Airflow UI:**
```
  http://localhost:8080
  username: admin
  password: admin
```
  **Open FastAPI docs:**
```
  http://localhost:8000/docs
```
  **To stop everything:**
```
  cd /home/dsal/AIR/airflow_rag_pipeline/airflow_project
  docker compose down
```

**Database**

**Run this:**
```
  cd /home/dsal/AIR/airflow_rag_pipeline/airflow_project
```
  docker compose exec postgres psql -U mlops -d ml_orchestration

  **Then inside PostgreSQL, run:**
```
  SELECT id, document_id, chunk_index, token_count, page_number
  FROM chunks
  ORDER BY chunk_index;
```
  **To see the chunk text too:**
```
  SELECT id, chunk_index, text
  FROM chunks
  ORDER BY chunk_index;
```
  **For shorter preview text:**
```
  SELECT id, chunk_index, LEFT(text, 200) AS preview
  FROM chunks
  ORDER BY chunk_index;
```
  **To exit PostgreSQL:**
```
  \q
```
  **Or run it directly in one command:**
```
  docker compose exec postgres psql -U mlops -d ml_orchestration \
    -c "SELECT id, chunk_index, LEFT(text, 200) AS preview FROM chunks ORDER BY chunk_index;"
```

**TO see Each Chunk by ID**

```

  docker compose exec postgres psql -U mlops -d ml_orchestration \
    -c "SELECT chunk_index, text FROM chunks WHERE document_id = 1 AND chunk_index = 1;"
```