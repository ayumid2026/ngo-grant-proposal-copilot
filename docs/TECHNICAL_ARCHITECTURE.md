# Technical Architecture

## Product

NGO Grant & Proposal Copilot

## Architecture Approach

The MVP will use a modular monolith architecture.

The system should remain simple enough for a small development
team while allowing future scaling.

## Frontend

Next.js + TypeScript

## Backend

Next.js application/API initially.

Backend responsibilities include:

- authentication
- authorization
- business logic
- AI orchestration
- document processing coordination
- database operations
- security controls

## Database

PostgreSQL through Supabase.

## Authentication

Supabase Auth initially.

## File Storage

Supabase Storage initially.

## AI

Multiple AI providers through an abstraction layer.

The application should avoid unnecessary dependence on a single
AI provider.

## Document Processing

PDF, DOCX and text documents will be processed into searchable
text and structured information.

## Retrieval

PostgreSQL + pgvector will be considered for semantic search
and RAG.

## Automation

n8n will be considered for external workflow automation.

## Version Control

Git + GitHub.

## CI/CD

GitHub Actions.

## Deployment

Cloud deployment to be selected during implementation.

## Security

The application must implement:

- authentication
- authorization
- organization-level data isolation
- secure secrets management
- input validation
- secure file handling
- audit logging
- appropriate backup and recovery
- human review for important AI-generated outputs

## Multi-Tenancy

The application will support multiple organizations.

Each organization's users, documents, proposals and data must
remain logically isolated.

## AI Principle

AI assists human professionals.

AI-generated outputs must be reviewable, editable and traceable
to source material where appropriate.
