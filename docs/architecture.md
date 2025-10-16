# System Architecture

## Overview
AutodocAI is an AI-assisted system that parses source code and automatically generates documentation, making it easier for teams to maintain and understand complex codebases.
## Components
1. **Code Parser**  
   Extracts functions, classes, and docstrings using Python's `ast` module.
2. **NLP Summarizer**  
   Uses pre-trained models to summarize or rewrite technical text into clean documentation.
3. **Database Layer**  
   PostgreSQL stores parsed entities and generated documentation.
4. **API Layer (FastAPI)**  
   Exposes endpoints for parsing, storing, and retrieving documentation.
5. **Frontend (React)**  
   Displays generated documentation with simple search and filtering.

## Data Flow Diagram
Code Files → Parser → NLP Model → Database → API → React UI

## Future Extensions
- Add multi-language parsing
- Enhance NLP model with fine-tuning
- Implement authentication and team-based workspaces
