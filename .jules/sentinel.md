## 2024-06-05 - 🛡️ Sentinel: [CRITICAL] Remove Hardcoded FRED API Key
**Vulnerability:** A hardcoded FRED API key (`10602e72ca70e4712235c4007cf7b072`) was found in `Code/00_SETUP.ipynb` where a validation check was evaluating if the configured key was equal to this value.
**Learning:** Hardcoded credentials shouldn't be included in source code, especially in publicly shared notebooks or repositories, as they can lead to unauthorized access and quota exhaustion.
**Prevention:** Always use placeholder values like `'YOUR_KEY_HERE'` in code examples or templates, and rely on environment variables or external configuration files to inject sensitive credentials during runtime.
