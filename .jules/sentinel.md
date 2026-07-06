## 2024-05-19 - Hardcoded FRED API Key
**Vulnerability:** A hardcoded, plaintext API key (`10602e72ca70e4712235c4007cf7b072`) was found in the configuration block of `Code/00_SETUP.ipynb` and its cell execution output.
**Learning:** Hardcoding credentials in Jupyter notebooks is a common oversight, as notebooks inherently persist inputs and output states across executions, saving them directly into `.ipynb` file structures.
**Prevention:** Never commit API keys directly into configuration dictionaries within code. Instead, rely on environmental variables, secure configuration files (e.g. `.env`), or securely input them dynamically at runtime and avoid running cells with secrets before committing.
