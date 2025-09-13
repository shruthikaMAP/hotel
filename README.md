# AI-driven Chatbot for INGRES (Demo Project)

**Author:** Shruthika Murugan
**Project:** AI-driven Virtual Assistant Chatbot for INGRES (SIH)

## Overview
This project is a demo implementation of an AI-driven chatbot that helps users interact with an Ingres database using natural language.
It includes a simple frontend (HTML/JS), a Node.js backend (Express) that does basic NL→SQL parsing, and an example DB connection using ODBC.

> NOTE: This is a demo starter kit. For production-quality NL→SQL, integrate an LLM (OpenAI/GPT) or an ML model (Rasa/Transformer-based parser).

## Project structure
- backend/
  - package.json
  - server.js
  - db.js
  - nl_to_sql.js
  - .env.example
- frontend/
  - index.html
  - style.css
  - app.js
- sql/
  - sample_data.sql
- demo_instructions.md

## Quick setup (backend)
1. Install Node.js (v16+ recommended).
2. In `backend/` folder, run:
   ```bash
   npm install
   ```
3. Create a `.env` file in `backend/` based on `.env.example` and provide your ODBC connection string for Ingres if available.
   Example `.env` content:
   ```env
   ODBC_CONN_STRING=Driver={Ingres};host=localhost;port=II6;db=mydb;uid=ingres;pwd=pass
   PORT=3000
   ```
4. Start the server:
   ```bash
   npm start
   ```

## Quick setup (frontend)
- Open `frontend/index.html` in your browser (or serve it with any static server).
- Chat with the bot in the UI. The frontend will call the backend `/api/chat` endpoint.

## SQL sample data
See `sql/sample_data.sql` for example table and sample rows you can load into your Ingres instance for testing.

## How it works (demo)
- Frontend sends user messages to backend `/api/chat`.
- Backend uses a small rule-based `nl_to_sql` module to convert simple natural-language queries into SQL.
- If a valid SQL is generated, the backend attempts to execute it against Ingres via ODBC and returns results.
- If no DB connection is configured or the query is non-executable, the backend responds with helpful text or simulated results.

## Next steps / Improvements
- Integrate an LLM (OpenAI/GPT) for robust NL→SQL translation (watch for prompts and safety).
- Add authentication and role-based access control.
- Expand multilingual support.
- Add a knowledge base (FAQ) with automatic learning from queries.

