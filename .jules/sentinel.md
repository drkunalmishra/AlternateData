## 2024-05-24 - Hardcoded FRED API Key

**Vulnerability:** A hardcoded FRED API key (`10602e72ca70e4712235c4007cf7b072`) was found in `Code/00_SETUP.ipynb`. It is used in a check to remind users to add their own API key, but the key itself is embedded in the repository.

**Learning:** This is a common pattern where a temporary or test key is left in the codebase by accident. Even if the key is restricted or just for an open API, it's a poor security practice to commit API keys to version control. It could be abused, leading to rate limiting or potential cost/abuse to the key owner.

**Prevention:** Never commit API keys to version control. Use placeholders like `'YOUR_KEY_HERE'` and rely on external configuration files (`config.json`), environment variables, or secrets management solutions to handle API keys.
