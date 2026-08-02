# Contributing

Thank you for your interest in contributing to this project! Here are some guidelines to help you get started.

## Code of Conduct

Please read and follow our [Code of Conduct](CODE_OF_CONDUCT.md) to keep our community welcoming and respectful.

## How to Contribute

### Reporting Bugs

If you find a bug, please open an issue using the [bug report template](.github/ISSUE_TEMPLATE/bug_report.md) and include as much detail as possible.

### Suggesting Features

Have an idea for a new feature? Open an issue using the [feature request template](.github/ISSUE_TEMPLATE/feature_request.md) and describe your suggestion.

### Submitting Pull Requests

1. Fork the repository and create your branch from `main`:

   ```bash
   git checkout -b feature/your-feature-name
   ```

2. Make your changes and ensure they follow the project's coding style.

3. Write or update tests as needed.

4. Run the test suite to make sure all tests pass:

   ```bash
   python -m pytest
   ```

5. Commit your changes with a clear and descriptive commit message:

   ```bash
   git commit -m "Add a short description of your change"
   ```

6. Push your branch and open a pull request against `main`.

## Development Setup

1. Clone the repository:

   ```bash
   git clone https://github.com/opprDev/template-basic.git
   cd template-basic
   ```

2. Create a virtual environment and install dependencies:

   ```bash
   python -m venv .venv
   source .venv/bin/activate   # On Windows: .venv\Scripts\activate
   pip install -r requirements.txt
   ```

## Style Guide

- Follow [PEP 8](https://pep8.org/) for Python code.
- Write clear, concise commit messages.
- Keep pull requests focused on a single change.

## License

By contributing, you agree that your contributions will be licensed under the [MIT License](LICENSE).
