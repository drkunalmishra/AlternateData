## 2024-05-23 - Hardcoded FRED API Key
**Vulnerability:** A hardcoded FRED API key ('10602e72ca70e4712235c4007cf7b072') was found in Code/00_SETUP.ipynb.
**Learning:** Hardcoded secrets can leak even if the main configuration block is sanitized, as developers might leave the actual key in conditionals or logging statements by accident.
**Prevention:** Use automated secret scanning tools in CI/CD pipelines.
