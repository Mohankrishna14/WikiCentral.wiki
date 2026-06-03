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