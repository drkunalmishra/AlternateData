## 2025-06-11 - [CRITICAL] Fix hardcoded API key in validation check
**Vulnerability:** A hardcoded FRED API key (`10602e72ca70e4712235c4007cf7b072`) was found in `Code/00_SETUP.ipynb` used in an `if` validation statement to remind the user to configure their own API key.
**Learning:** Hardcoded credentials can easily sneak into codebases when authors try to write user-friendly validation checks (e.g., checking if the user's input equals the author's own key by mistake). This highlights the need to scan not only configuration variables but also control flow logic.
**Prevention:** Avoid writing explicit checks against actual credentials. Validate against expected default/placeholder values (e.g. `YOUR_KEY_HERE` or empty strings) instead.
