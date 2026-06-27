## 2024-05-24 - Hardcoded FRED API Key
**Vulnerability:** A hardcoded API key (10602e72ca70e4712235c4007cf7b072) was found in `Code/00_SETUP.ipynb`.
**Learning:** Hardcoded credentials can easily be leaked in public repositories or logs. They were likely left over from testing or an accidental commit.
**Prevention:** Remove hardcoded credentials from source code. Use placeholders (like 'YOUR_KEY_HERE') and load credentials from secure environment variables or configuration files that are ignored by version control.
