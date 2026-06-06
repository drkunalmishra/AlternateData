## 2024-05-24 - [Remove Hardcoded API Key]
**Vulnerability:** Found a hardcoded FRED API key (`10602e72ca70e4712235c4007cf7b072`) inside the `Code/00_SETUP.ipynb` configuration dictionary.
**Learning:** Hardcoded secrets in Jupyter notebooks are common in data science projects where rapid prototyping leads to committing personal keys.
**Prevention:** Always use environment variables or require users to provide their own keys explicitly via an external configuration file or manual input.
