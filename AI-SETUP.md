# Acadora AI Teacher — secure setup

1. Deploy this project to the existing Netlify site using its connected Git repository.
2. In Netlify, open **Project configuration → Environment variables** (the exact menu label may vary) and add `OPENAI_API_KEY` with the API key created by the account owner.
3. Optionally add `ACADORA_AI_MODEL` to select a supported model. The default is `gpt-4.1` for stronger tutoring quality; the model can be changed server-side without editing the public website.
4. Trigger a new deploy after setting the variables. Test `/.netlify/functions/acadora-tutor` from the AI Teacher page.

**Security and cost:** Never place an API key in `app.html`, `index.html`, browser storage, or a public repository. Keep the key private, set provider usage notifications/budgets, and monitor requests. The endpoint limits request size, chat history and output length, but a production public launch should add durable per-account rate limits, abuse monitoring and authentication before opening access broadly. API usage is billed separately by the provider; it is not automatically unlimited. An adult account owner should handle provider eligibility, billing and secret management.

The front-end topic search works locally without an API key. The AI Teacher interface also loads without a key, but live replies remain unavailable until the secure Netlify environment variable is configured.
