# Harry's AI Friend Mentor

A Streamlit conversational assistant project that uses the Groq API and includes voice input/output code.

## Requirements

- Python 3.8 or newer
- Packages listed in `requirements.txt`
- A Groq API key stored in the `GROQ_API_KEY` environment variable

Do not put API keys in source files or commit them to Git.

## Run locally

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
export GROQ_API_KEY="your-key"
streamlit run HarryAi.py
```

On Windows PowerShell, set the key for the current session with:

```powershell
$env:GROQ_API_KEY = "your-key"
streamlit run HarryAi.py
```

The application cannot start without `GROQ_API_KEY`. This repository has not been verified for deployment or for any performance or user-count claims.
