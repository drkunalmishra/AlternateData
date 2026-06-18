## 2026-06-18 - [Sentinel] Remove hardcoded FRED API Key from notebook
**Vulnerability:** Found a hardcoded, seemingly real FRED API key (10602e72ca70e4712235c4007cf7b072) present as a fallback check in Code/00_SETUP.ipynb.
**Learning:** Hardcoded API keys in configuration scripts can leak secrets into version control, making them publicly accessible.
**Prevention:** Remove the hardcoded string and compare against empty strings or explicitly check if the key is 'YOUR_KEY_HERE'.
