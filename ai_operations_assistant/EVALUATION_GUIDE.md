# Mentor Evaluation Guide

## Project

**AI Operations Assistant Using Agentic AI**

A conversational IT support application that combines Streamlit, LangGraph, OpenAI, and SQLite.

## Evaluation objectives

1. Verify that the application starts correctly.
2. Confirm knowledge-base answers are retrieved through an agent tool.
3. Confirm ticket lookup requires and uses an Employee ID.
4. Confirm a new ticket is created with an `Open` status.
5. Confirm duplicate ticket creation is prevented.
6. Review the live Streamlit ticket sidebar and session reset behavior.

## Setup

### Windows PowerShell

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r requirements.txt
Copy-Item .env.example .env
notepad .env
.\run_app.ps1
```

Add the mentor's OpenAI API key to `.env`:

```text
OPENAI_API_KEY=your_api_key_here
```

Do not commit or share `.env`.

## Recommended demo sequence

### 1. Knowledge lookup

Ask:

```text
How do I reset my VPN password?
```

Expected: the assistant uses the knowledge-base tool and explains the seeded VPN reset workflow.

### 2. Existing ticket lookup

Ask:

```text
Show me the tickets for EMP1024
```

Expected: the lookup tool retrieves `TIC-1001` and its `In Progress` status.

### 3. Ticket creation

Ask:

```text
Create a Wi-Fi ticket for EMP2001 because the guest network is unavailable
```

Expected: the agent creates a ticket with status `Open` and returns a generated ticket ID.

### 4. Duplicate prevention

Repeat the same ticket request:

```text
Create a Wi-Fi ticket for EMP2001 because the guest network is unavailable
```

Expected: the system identifies the duplicate and returns the existing ticket ID instead of creating another record.

## Source review

- `app.py` - Streamlit interface, chat state, live sidebar, and graph streaming.
- `agent.py` - LangGraph state graph, OpenAI model, tool binding, and routing.
- `tools.py` - Knowledge search and SQLite ticket operations.
- `it_support.db` - Demo database containing seeded knowledge and ticket data.
- `run_app.ps1` - Windows startup script with virtual environment and API-key checks.
- `AI_Operations_Assistant_Project_Presentation.pptx` - Project presentation deck.

## Safety and quality points

- Employee IDs are required before ticket lookup or creation.
- Duplicate tickets are prevented by matching Employee ID and issue text.
- Ticket IDs are returned only from database/tool output.
- The UI refreshes after graph updates so the sidebar reflects database mutations.
- API credentials are externalized to `.env` or environment variables.
