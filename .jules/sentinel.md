## 2024-06-14 - [Hardcoded Secret in Setup Notebook]
**Vulnerability:** Found a hardcoded FRED API key (`10602e72ca70e4712235c4007cf7b072`) in the `Code/00_SETUP.ipynb` notebook.
**Learning:** The hardcoded API key was probably left there for testing or just as a mistake when configuring the initial project setup. It can be viewed by anyone and is a critical security vulnerability.
**Prevention:** Avoid putting API keys directly in source code. Make use of environment variables or provide clear instructions on how to set API keys as configuration files securely.
