## 2025-06-12 - Sentinel: Fix Hardcoded Secrets
**Vulnerability:** Found a hardcoded FRED_API_KEY in Code/00_SETUP.ipynb.
**Learning:** Hardcoded API keys pose a critical risk, as they can be easily abused if leaked. The notebook was previously relying on a specific string comparison for validation.
**Prevention:** Avoid committing hardcoded sensitive data. In templates or examples, prefer descriptive placeholders like "YOUR_KEY_HERE" to indicate where users must inject their own securely-managed secrets.
