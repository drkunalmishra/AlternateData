## 2024-06-25 - Hardcoded API Key
**Vulnerability:** A hardcoded FRED API key (`10602e72ca70e4712235c4007cf7b072`) was found in `Code/00_SETUP.ipynb`.
**Learning:** Hardcoded credentials can lead to unauthorized access and potential financial or data loss.
**Prevention:** Use environment variables, a prompt for input, or a secure configuration file instead of hardcoding secrets directly into code.
