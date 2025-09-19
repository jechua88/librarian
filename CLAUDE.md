# Librarian Development Guidelines

Auto-generated from all feature plans. Last updated: 2025-09-19

## Active Technologies
- Python 3.11 + Parsers for PDF/DOCX/XLSX/TXT, optional Tesseract OCR, scikit-learn, FastAPI, SQLite (001-the-agent-reads)
- SQLite for hashes/features/transaction log (001-the-agent-reads)

## Project Structure
```
src/
├── models/
├── services/
├── cli/
└── lib/

tests/
├── contract/
├── integration/
└── unit/
```

## Commands
cd src && pytest && ruff check .

## Code Style
Python 3.11: Follow standard conventions

## Recent Changes
- 001-the-agent-reads: Added Python 3.11 + Parsers for PDF/DOCX/XLSX/TXT, optional Tesseract OCR, scikit-learn, FastAPI, SQLite

<!-- MANUAL ADDITIONS START -->
<!-- MANUAL ADDITIONS END -->