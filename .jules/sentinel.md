## 2026-05-25 - [Remove hardcoded API key from Code/00_SETUP.ipynb]
**Vulnerability:** Found a hardcoded FRED API key ('10602e72ca70e4712235c4007cf7b072') in the Jupyter notebook Code/00_SETUP.ipynb. The API key was hardcoded in the if statement check: `if CONFIG['FRED_API_KEY'] == '10602e72ca70e4712235c4007cf7b072':`
**Learning:** Hardcoding API keys is a significant security risk as it exposes credentials to anyone who has access to the codebase. The key was inadvertently left in the code as a comparison value to check if it was set, instead of a placeholder like 'YOUR_KEY_HERE'.
**Prevention:** Always use a placeholder like 'YOUR_KEY_HERE' in template code and ensure API keys are retrieved securely from environment variables or configuration files.
