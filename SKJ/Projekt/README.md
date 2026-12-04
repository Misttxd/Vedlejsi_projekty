# Object Storage API (S3-like)

A semester backend project created in Python using the FastAPI framework. It implements a fully functional S3-style interface for managing buckets and storing files.

## Description
The project is a RESTful backend that simulates AWS S3 object storage behavior. It allows users to create buckets, upload files (objects) to them, manage their metadata, and monitor the volume of transferred and stored data for billing purposes. All metadata is stored in a relational SQLite database using SQLAlchemy ORM, and migrations are managed by Alembic.

## Feature Overview
- **Bucket management**: Creating, listing, and deleting buckets with name uniqueness checks.
- **Object operations**: Uploading, downloading, and deleting files.
- **Soft Delete**: Logical file deletion with the option to restore or permanently delete files.
- **Billing and limits**: Middleware for counting and limiting the number of requests and transferred bytes.
- **Data persistence**: SQLAlchemy ORM with a relational SQLite database for storing metadata.
- **Database migrations**: Alembic migration scripts for managing schema changes.

## Running and Installation

**Python 3.9** (or newer) is required to run the API.

### 1. Preparing the virtual environment:
```bash
python -m venv .venv
source .venv/bin/activate  # Na Windows: .venv\Scripts\activate
```

### 2. Installing dependencies:
```bash
pip install -r requirements.txt
```

### 3. Applying database migrations (Alembic):
```bash
alembic upgrade head
```

### 4. Starting the development server:
```bash
uvicorn main:app --reload
```
After startup, interactive documentation (Swagger UI) is available at `http://127.0.0.1:8000/docs`.
