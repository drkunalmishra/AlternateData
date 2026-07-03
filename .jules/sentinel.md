## 2024-07-03 - Removed hardcoded FRED API key
**Vulnerability:** A hardcoded FRED API key (`10602e72ca70e4712235c4007cf7b072`) was found in `Code/00_SETUP.ipynb` checking if the user hadn't changed it from the author's local copy, likely unintentionally left behind in the conditional statement.
**Learning:** Hardcoded secrets can persist in code structures meant for condition-checking defaults (like checking if the user still has the developer's key) even if the main assignment block was scrubbed.
**Prevention:** Remove all occurrences of secret values across the entire codebase rather than just the variable assignment location. Make sure checking conditions use a generic placeholder like `'YOUR_KEY_HERE'` rather than the actual key string.
