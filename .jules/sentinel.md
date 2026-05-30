## 2024-05-18 - [CRITICAL] Remove Hardcoded FRED API Key Check
**Vulnerability:** Found a hardcoded API key check (`if CONFIG['FRED_API_KEY'] == '10602e72ca70e4712235c4007cf7b072':`) in `Code/00_SETUP.ipynb`. Although it was checking if it matched a specific key, hardcoding the key in the source code can expose the key if the file is shared or checked into version control.
**Learning:** Checking for an uninitialized key shouldn't be done against an actual hardcoded key. It should check for an empty string, null, or a dummy string like 'YOUR_KEY_HERE'.
**Prevention:** Never hardcode secrets in source files, even for equality checks.
