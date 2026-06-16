## 2024-06-16 - 🛡️ Sentinel: [CRITICAL] Fix Hardcoded FRED API Key
**Vulnerability:** Found a hardcoded, real FRED API key (`10602e72ca70e4712235c4007cf7b072`) embedded inside the setup notebook `Code/00_SETUP.ipynb` in a conditional check string.
**Learning:** Hardcoded secrets often slip through if left inside print statements, sanity checks, or documentation/prompt strings in notebooks intended for distribution. A notebook execution check might have needed the specific key, but left it hardcoded in the condition instead of comparing to the placeholder.
**Prevention:** Ensure dummy placeholders like `'YOUR_KEY_HERE'` or empty strings are used instead of real API keys when checking if a user has populated an environment or configuration variable.
