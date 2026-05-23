## 2024-05-18 - [Hardcoded Secret in Config check]
**Vulnerability:** A hardcoded API key (`10602e72ca70e4712235c4007cf7b072`) is left in the setup Jupyter notebook as a comparison value for a missing configuration value.
**Learning:** Hardcoded credentials even used just as placeholders or conditionals can be leaked. It indicates that the key was present in previous commits or might be valid.
**Prevention:** Avoid writing real credentials in the codebase, use environmental variables or prompt user for secrets, or dummy strings like `YOUR_KEY_HERE`.
