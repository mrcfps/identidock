# Contributing to Identidock

Thank you for your interest in contributing to Identidock! This project follows a few simple guidelines to ensure code quality and consistency.

## Getting Started

1. Fork the repository on GitHub.
2. Clone your fork locally.
3. Ensure you have Docker and Docker Compose installed.

## Development Environment

You can start the development environment using Docker Compose:

```bash
docker-compose up
```

The application will be available at `http://localhost:5000`.

## Running Tests

Before submitting a pull request, please ensure all tests pass. You can run the tests using the following command:

```bash
docker-compose run identidock python tests.py
```

## Pull Request Process

1. Create a new branch for your feature or bugfix.
2. Write clear, concise commit messages.
3. Ensure your code follows PEP 8 standards.
4. Update the documentation if necessary.
5. Submit a pull request to the main repository.

All pull requests will be reviewed by maintainers before being merged.
