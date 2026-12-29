# Harry's AI Friend Mentor

A Streamlit conversational assistant project that uses the Groq API and includes voice input/output code.

## Security and configuration

The application reads its Groq credential from the `GROQ_API_KEY` environment variable. Do not hardcode credentials in source files or commit a real `.env` file.

If a credential was previously committed or exposed, revoke or rotate it in the provider dashboard before using the application. Removing a credential from the latest source does not invalidate an exposed key or erase it from Git history.

## Setup

1. Create and activate a Python virtual environment.
2. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

3. Set the API key in your shell:

   ```bash
   export GROQ_API_KEY="your_groq_api_key_here"
   ```

   Alternatively, create a local `.env` file using `.env.example`. Keep that file out of version control.

4. Start the Streamlit application:

   ```bash
   streamlit run HarryAi.py
   ```

The app displays a configuration message instead of attempting an API request when `GROQ_API_KEY` is missing.

## Project files

- `HarryAi.py` — Streamlit application entry point.
- `requirements.txt` — Python package dependencies.
- `.env.example` — placeholder configuration template.

Deployment and runtime behaviour have not yet been independently verified.
