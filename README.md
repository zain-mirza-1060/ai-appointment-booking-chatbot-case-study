# AI-Powered Appointment Scheduling Chatbot Platform

> A full-stack, microservice-based chatbot that lets users book appointments through natural-language conversation, backed by a switchable LLM layer.

**Period:** Feb 2026 – Mar 2026 · **Role:** Full Stack AI Engineer · **Team:** Product engineering team

## Overview

Scheduling appointments usually means filling in forms or going back and forth with a human. This platform replaces that with a conversational assistant: a user signs in, chats in free-form language, and the system works out the desired date, time, service type and intent, asks for anything missing, and confirms the booking.

The system consists of a web client, a REST backend that owns users and appointments, and a dedicated AI microservice that runs the conversation logic against a large language model. The whole stack runs locally or in a deployment as a set of containers.

## My contribution

- Built the LangChain conversation service with schema-validated LLM output and a provider-agnostic model layer
- Built the Express API with JWT auth, validation, rate limiting and error-handling middleware
- Designed the PostgreSQL schema, migrations and indexes, and set up Docker Compose with unit, integration and end-to-end tests

## Architecture

The platform is a small microservice system. A browser-based frontend talks to a REST backend using token-based authentication. The backend persists data in a relational database and forwards chat messages to a separate Python AI service. That service uses an LLM provider to extract structured booking details, keeps per-session conversation state, and books the appointment by calling back into the backend. Container orchestration wires the four services together.

```mermaid
flowchart LR
    n_user(["User"])
    subgraph sg1["Client"]
        n_frontend["Web Frontend"]
    end
    subgraph sg2["Backend"]
        n_backend["REST Backend API"]
        n_ai["AI Chat Service"]
    end
    subgraph sg3["Data"]
        n_db[("Relational Database")]
        n_localstore[("AI Service Local File Storage")]
    end
    subgraph sg5["External services"]
        n_llm{{"External LLM Providers"}}
    end
    n_user -->|chats and books via browser| n_frontend
    n_frontend -->|REST calls with JWT| n_backend
    n_backend -->|users, appointments, sessions| n_db
    n_backend -->|forwards chat messages| n_ai
    n_ai -->|structured extraction and replie| n_llm
    n_ai -->|creates appointments via API| n_backend
    n_ai -->|persists appointment and log dat| n_localstore
```

### How it works

1. The user logs in and opens the chat page in the frontend.
2. Each message is sent to the backend, which validates it, applies rate limiting and relays it to the AI service.
3. The AI service loads the session's memory and state, then asks the LLM to return structured fields (date, time, service type, intent), resolving relative dates and checking availability.
4. If details are missing, it replies with a follow-up question; once complete and confirmed, it creates the appointment through the backend API.
5. The backend stores the appointment in the database, and the frontend shows a confirmation card.

## Key capabilities

**Conversational booking**
- Structured extraction of date, time, service type and intent from free-form chat
- Follow-up questions for missing fields, relative-date handling and explicit confirmation
- Per-session conversation memory and a state manager that tracks booking progress

**LLM flexibility**
- Provider abstraction allowing OpenAI or Anthropic models to be selected by configuration

**Backend API**
- Signup and login with hashed passwords and JWT issuance/verification
- Appointment endpoints with request validation
- Chatbot token and message-proxy endpoints
- Rate limiting, centralized error handling, request logging and interactive API documentation

**Frontend**
- Login/signup forms and protected routes
- Chat interface with message list, input and appointment confirmation card
- Client state managed centrally; a real-time WebSocket client utility exists but is only partially wired up (no matching server)

**Data**
- Relational schema for users, appointments and chat sessions, with indexes, seed data and versioned migrations

## Engineering highlights

- Microservice separation: product API and AI logic are independent services with clear HTTP boundaries
- Schema-constrained LLM output (typed validation) to make model responses reliable
- Provider-agnostic LLM abstraction, tested in isolation
- Layered backend (routes, controllers, services, models) with middleware for auth, validation, rate limiting and errors
- Database migrations and explicit indexing
- Layered testing: unit and integration tests in each service plus browser-based end-to-end tests
- Containerized stack with healthchecks and startup ordering via Docker Compose
- Linting and formatting tooling across JavaScript/TypeScript and Python

## Tech stack

| Layer | Technology |
|---|---|
| Frontend | Next.js, React, TypeScript, Redux Toolkit, Tailwind CSS, Axios |
| Backend | Node.js, Express, JWT, bcrypt, Swagger |
| AI service | Python, FastAPI, LangChain, Pydantic |
| LLM providers | OpenAI, Anthropic |
| Database | PostgreSQL, node-pg-migrate |
| Testing | Jest, Supertest, Playwright, pytest |
| Infrastructure | Docker, Docker Compose |
| Tooling | ESLint, Prettier, Pylint |

## About this repository

The source code for this project is proprietary and is not included; this repository contains only the case study.
