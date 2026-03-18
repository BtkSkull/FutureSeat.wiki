19-3-2026 : Configured environment variables using .env and pydantic settings
- Set up PostgreSQL connection using SQLAlchemy engine
- Implemented database session management (SessionLocal, get_db)
- Created Base model for ORM mapping

- Added College model (id, name, branch, cutoff_rank)
- Defined Pydantic schemas for request/response validation

- Implemented API routes:
  - GET /api/v1/colleges (fetch all colleges)
  - POST /api/v1/colleges (create new college)

- Enabled table creation using Base.metadata.create_all for initial setup

- Verified end-to-end flow:
  FastAPI → DB connection → insert → fetch

This establishes the core backend foundation for persistent data handling.