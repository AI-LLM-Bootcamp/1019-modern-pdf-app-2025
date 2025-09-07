# Modern PDF CRUD App - Backend (2025)

A modern FastAPI backend with Poetry dependency management for PDF CRUD operations with AWS S3 integration.

## Technology Stack (2025)

- **Python**: 3.13.3
- **FastAPI**: 0.115.6
- **Poetry**: 2.1.4 (dependency management)
- **SQLAlchemy**: 2.0.36
- **Pydantic**: v2.10.4
- **Alembic**: 1.14.0 (database migrations)
- **PostgreSQL**: Database
- **AWS S3**: File storage

## Setup Instructions

### Prerequisites
- Python 3.13.3
- Poetry 2.1.4
- PostgreSQL database
- AWS S3 bucket and credentials

### Installation

1. Install dependencies with Poetry:
```bash
poetry install
```

2. Activate the virtual environment:
```bash
poetry shell
```

3. Create `.env` file with your configuration:
```bash
DATABASE_HOST=your-database-host
DATABASE_NAME=your-database-name
DATABASE_USER=your-database-user
DATABASE_PASSWORD=your-database-password
DATABASE_PORT=5432
AWS_KEY=your-aws-access-key
AWS_SECRET=your-aws-secret-key
AWS_S3_BUCKET=your-s3-bucket-name
```

4. Run database migrations:
```bash
alembic upgrade head
```

5. Start the development server:
```bash
uvicorn main:app --reload
```

The API will be available at `http://localhost:8000`

## API Documentation

- Interactive API docs: `http://localhost:8000/docs`
- Alternative API docs: `http://localhost:8000/redoc`

## Key Differences from Original Version

- **Poetry instead of pip**: Better dependency management and virtual environment handling
- **Latest 2025 dependencies**: All packages updated to their latest stable versions
- **Python 3.13.3**: Latest Python version with performance improvements
- **Same functionality**: All API endpoints and features remain identical

## Available Endpoints

- `POST /pdfs` - Create a new PDF record
- `POST /pdfs/upload` - Upload PDF file to S3
- `GET /pdfs` - Get all PDFs (with optional filtering)
- `GET /pdfs/{id}` - Get specific PDF by ID
- `PUT /pdfs/{id}` - Update PDF record
- `DELETE /pdfs/{id}` - Delete PDF record