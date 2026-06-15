## 2024-05-24 - [Remove Hardcoded API Key Check]
**Vulnerability:** A hardcoded API key (`10602e72ca70e4712235c4007cf7b072`) was found in a conditional check in `Code/00_SETUP.ipynb`.
**Learning:** Hardcoding secrets or checking against hardcoded secrets can expose them if the code is public. It indicates poor secret management.
**Prevention:** Use placeholder values like `YOUR_KEY_HERE` for conditionals or environment variables. Do not include actual keys in source files.
