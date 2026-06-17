## 2024-05-24 - [Hardcoded API Key Removed]
**Vulnerability:** A hardcoded FRED API key was found in a conditional statement in `Code/00_SETUP.ipynb`.
**Learning:** Even when developers remove secrets from variable assignments (e.g., setting `'FRED_API_KEY': ''`), they sometimes forget to remove the secret from conditional checks (e.g., checking if the key equals the original hardcoded value instead of checking against a placeholder like `'YOUR_KEY_HERE'`). This is a specific pattern in this codebase where the key was leaked in an equality check.
**Prevention:** Rather than checking against a specific hardcoded valid key, one should simply check against the default placeholder like `YOUR_KEY_HERE` or check if the key is empty.
