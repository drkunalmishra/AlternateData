## 2024-07-08 - Remove hardcoded FRED API Key
**Vulnerability:** A hardcoded FRED API Key ('10602e72ca70e4712235c4007cf7b072') was discovered in the `Code/00_SETUP.ipynb` file. It was being used in an equality check to print a reminder.
**Learning:** Hardcoded credentials can easily leak through source control. The author used it in an equality check to ensure the user changed the key before running the code.
**Prevention:** Use a placeholder string like 'YOUR_KEY_HERE' in configuration templates and check against that placeholder instead of a real API key.
