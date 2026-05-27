## 2024-05-27 - Hardcoded FRED API Key
**Vulnerability:** Found a hardcoded FRED API key ('10602e72ca70e4712235c4007cf7b072') referenced in `Code/00_SETUP.ipynb` logic, acting as the placeholder value to detect if a key has been configured, meaning the user left their actual key in the code during development/sharing, and the fallback logic is checking against their hardcoded key rather than 'YOUR_KEY_HERE'.
**Learning:** In a data science project, users often hardcode keys and then try to clean it up, but leave fragments or check logic using the old key instead of a generic placeholder.
**Prevention:** Use a generic placeholder like 'YOUR_KEY_HERE' in configuration dictionaries and checks, and use environment variables for sensitive API keys where possible.
