ICT REVERSAL AI DETECTOR V5 — CHAT UPGRADE

What's included:
- Preserves the uploaded V1.2.0 chart analysis workflow, ICT evidence checks,
  forex/crypto/metals/indices selector, Gemini model fallback and report download.
- Adds an ICT Q&A chat agent with conversational follow-up context.
- Chat answers can use the latest M15 analysis and the uploaded M15 + HTF images.
- Adds clear-chat and downloadable chat transcript controls.
- Keeps chat in the active Streamlit session; it is not permanent storage.

Install:
1. Extract this ZIP.
2. Replace app.py and requirements.txt in your GitHub repository.
3. In Streamlit Community Cloud → App → Settings → Secrets, retain:
   GEMINI_API_KEY = "YOUR_GOOGLE_AI_STUDIO_KEY"
4. Commit/push to GitHub and wait for redeployment.
5. Open the app and analyze a chart, then use the ICT AI Chat Agent at the bottom.

Optional environment/secrets:
GEMINI_MODEL = "your-enabled-image-capable-gemini-model"
GEMINI_FALLBACK_MODELS = "backup-model-1,backup-model-2"

Important:
- Model availability, image support and quota depend on your Google AI Studio project.
- The app does not add an OpenAI API dependency.
- The chat is educational, not a trade execution system. It must not invent prices,
  backtest results or unverified chart evidence.
