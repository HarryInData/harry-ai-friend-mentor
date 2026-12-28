# Harry's AI Friend Mentor

A Streamlit conversational assistant project that uses the Groq API and includes voice input/output code.

## Security status

The application now reads its Groq credential exclusively from the `GROQ_API_KEY` environment variable. The previously embedded credential must still be revoked or rotated in the Groq console before running this project; removing a key from source does not invalidate the exposed credential or erase it from Git history.

Do not run the app until the previously exposed credential has been revoked or rotated.

## Configuration

Set `GROQ_API_KEY` in the environment used to launch Streamlit. For local development, you can create a private `.env` file if your environment loads it, but never commit that file. The application itself reads the environment variable and does not load secrets from source code.

If the variable is missing, the chat responds with a configuration message instead of attempting an unauthenticated Groq request.

## Run

After rotating the exposed credential and setting the environment variable:

```bash
pip install -r requirements.txt
streamlit run HarryAi.py
```

## Project files

- `HarryAi.py` — Streamlit application entry point.
- `requirements.txt` — Python package dependencies.

This repository has not been verified for deployment or for performance or user-count claims.
