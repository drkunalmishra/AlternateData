## 2024-05-24 - [Hardcoded Secret]
**Vulnerability:** Found a hardcoded FRED API key (`10602e72ca70e4712235c4007cf7b072`) inside the `Code/00_SETUP.ipynb` notebook.
**Learning:** Even setup or config-generating scripts shouldn't contain hardcoded production keys.
**Prevention:** Rely on external config, environment variables or prompt the user for input.
