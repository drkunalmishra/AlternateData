## 2024-05-22 - Hardcoded Secret in Setup Notebook
**Vulnerability:** A real FRED API key (`10602e72ca70e4712235c4007cf7b072`) was left hardcoded inside a setup script (`Code/00_SETUP.ipynb`), specifically functioning as the fallback comparison to check if the user had modified the placeholder.
**Learning:** Hardcoded credentials can easily slip into codebase via copy-paste errors when developers write conditional logic or debug statements during setup.
**Prevention:** Rather than checking against a real key or debugging secret, configuration checks should test for absence of data (e.g. `""`) or explicitly defined dummy strings (`"YOUR_KEY_HERE"`). Use environment variables and secrets scanners via CI/CD.
