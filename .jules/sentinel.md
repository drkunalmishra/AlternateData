## 2026-06-10 - Hardcoded FRED API Key
**Vulnerability:** A hardcoded FRED API key ('10602e72ca70e4712235c4007cf7b072') was found in the notebook `Code/00_SETUP.ipynb`.
**Learning:** Hardcoded secrets in source code, especially in notebooks meant to be shared or tracked via version control, can lead to unauthorized access and abuse of the API quota.
**Prevention:** Use placeholder strings like 'YOUR_KEY_HERE' and rely on environment variables, external configuration files, or user inputs to supply sensitive keys at runtime.
