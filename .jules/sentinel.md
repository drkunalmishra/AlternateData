## 2024-06-21 - Hardcoded FRED API Key
**Vulnerability:** A hardcoded FRED API key (`10602e72ca70e4712235c4007cf7b072`) was found in `Code/00_SETUP.ipynb`.
**Learning:** Hardcoded API keys are a critical security risk. They can be exposed if the code is shared or pushed to a public repository. The code seems to use it as a default or a check.
**Prevention:** Never hardcode secrets in the codebase. Use environment variables or prompt the user for input. We should replace the hardcoded key with a placeholder or standard value like `'YOUR_KEY_HERE'` and handle it properly.
