# Contributing to QrGenerator

Contributions are welcome — small improvements to the script are the most useful kind.

## How to contribute

1. Fork the repository.
2. Create a branch for your change (`git checkout -b feature/your-feature`).
3. Commit your changes with a clear message in English.
4. Open a Pull Request describing what you changed.

For bugs or suggestions, open an [Issue](https://github.com/mirconegri/QrGenerator/issues).

## Guidelines

- Keep the tool dependency-light and offline: it must work with no network calls and no configuration.
- Test your change by running `python3 import_qr_code.py` (dependencies: `python3 -m pip install "qrcode[pil]"`, Python 3.10+) with a sample URL and scanning the generated `qrcode.png`.
- Do not commit generated `qrcode.png` files or your `venv/` — `.gitignore` already covers both.
