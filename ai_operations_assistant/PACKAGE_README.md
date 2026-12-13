# AI Operations Assistant - Evaluation Package

This package contains the complete source code and mentor presentation for the AI Operations Assistant project.

## Included files

```text
app.py
agent.py
tools.py
it_support.db
requirements.txt
run_app.ps1
.env.example
EVALUATION_GUIDE.md
AI_Operations_Assistant_Project_Presentation.pptx
```

## Requirements

- Windows 10 or 11
- Python 3.12
- PowerShell
- OpenAI API key

## Fast setup

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r requirements.txt
Copy-Item .env.example .env
.\run_app.ps1
```

Add the API key to `.env`, then start the application.

## Demonstration

Follow `EVALUATION_GUIDE.md` for a four-step live demo.
