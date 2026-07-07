## 2024-05-24 - Hardcoded FRED API Key
**Vulnerability:** A hardcoded FRED API key ([REDACTED]) was found directly in the code logic for the configuration fallback.
**Learning:** The configuration logic used a specific API key instead of the intended placeholder to verify if a user had set their own key.
**Prevention:** Always use environment variables or explicit placeholder strings (like "YOUR_KEY_HERE") for logic checking if a credential is set, never hardcode actual sensitive values.
