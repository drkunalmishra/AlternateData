## 2025-06-30 - Remove hardcoded FRED API Key
**Vulnerability:** A hardcoded FRED API key (`[REDACTED]`) was found in the notebook `Code/00_SETUP.ipynb`.
**Learning:** The hardcoded API key was committed into the notebook which shouldn't contain the real key for security reasons.
**Prevention:** The key should be redacted and provided at runtime, e.g. via an environment variable, an external configuration file or just replaced with a dummy string for documentation.
