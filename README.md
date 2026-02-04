# DAT1-Assignment-V2

SQLite Development Assignment

## Project Structure

```
├── .vscode/          # VS Code configuration
├── sql/              # SQL files and database
├── src/              # Source code
├── tests/            # Pytest unit tests
├── pyproject.toml    # Python project configuration
└── requirements.txt  # Python dependencies
```

## Prerequisites

- Python 3.8 or higher
- VS Code (recommended)

## Setup

1. **Install Python dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

2. **Install VS Code extensions (recommended):**
   - Open this project in VS Code
   - Accept the recommended extensions prompt, or install manually:
     - SQLTools
     - SQLTools SQLite Driver
     - Python
     - Pylance

## Running Tests

Run pytest from the project root:

```bash
pytest
```

Or with verbose output:

```bash
pytest -v
```

## SQLite Usage

SQL files should be placed in the `sql/` directory. The VS Code SQLTools extension is configured to work with a SQLite database at `sql/database.db`.