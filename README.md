# AutodocAI 
**Automated Technical Documentation Generator**

## Overview
AutodocAI automatically parses your python codebase, extracts docstrings and comments, and uses AI to generate clean, human-readable technical documentation.

### Key Features
- Parse Python code using AST(Abstract Syntax Tree)
- Auto-generate documentation with NLP (Hugging Face transformers)
- Store and retrieve docs via FastAPI + PostgreSQL
- Browse and search docs from a React-based UI

### Tech Stack
- **Backend:** FastAPI (Python)
- **Frontend:** React
- **Database:** PostgreSQL
- **AI/NLP:** Hugging Face Transformers (`distilbart-cnn-12-6`)
- **ORM:** SQLAlchemy

### Current Status
**Phase 1**: Barebone MVP  
- Architecture defined  
- Backend setup in progress  