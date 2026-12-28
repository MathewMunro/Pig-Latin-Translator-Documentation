# Pig Latin Translator

A desktop application written in Python that translates English text into Pig Latin. It features a graphical user interface built with Tkinter and supports preservation of punctuation, whitespace and capitalisation.

## Features

- Translates words beginning with consonants, consonant clusters and vowels.
- Handles `qu` combinations and uses `y` as a vowel when appropriate.
- Preserves punctuation, whitespace, line breaks and accented letters.
- Handles contractions and possessive apostrophes.
- Supports hyphenated words and CamelCase expressions.
- Recognises several common name prefixes, including `Mc`, `O'` and `D'`.
- Maintains appropriate capitalisation, including uppercase acronyms.
- Provides a graphical interface with editable input and read-only output.
- Includes translation, copy, clear and quit controls.
- Supports text-to-speech using available operating-system speech engines.
- Provides keyboard shortcuts and text-editing context menus.

## Requirements

- Python 3.11–3.14.
- Tkinter, which is normally included with standard Python installations.
- An available speech engine for text-to-speech functionality.

The application uses Python's standard library and does not require third-party packages to run.

## Running the application

From the repository directory, run:

```powershell
python pig_latin_translator_app.py
```

Alternatively, open `pig_latin_translator_app.py` in an IDE such as PyCharm and run it directly.

## Automated testing

The project includes automated unit tests for the translation engine and graphical interface.

To run the complete test suite and Ruff linting checks, execute:

```powershell
python tests/pre_commit_checks.py
```

The script runs both checks and returns a non-zero exit code if either fails.

Alternatively, the individual checks can be run separately:

```powershell
python -m unittest discover -s tests -v
ruff check .
```

## Project structure

| File or directory | Purpose |
|---|---|
| `pig_latin_translator_app.py` | Tkinter graphical application and text-to-speech integration. |
| `_pig_latin_translator_support.py` | Pig Latin translation logic and text processing. |
| `tests/test_translation.py` | Automated translation-engine tests. |
| `tests/test_gui.py` | Automated graphical-interface tests. |
| `tests/pre_commit_checks.py` | Runs unit tests and Ruff linting. |
| `pyproject.toml` | Ruff configuration. |
| `.github/workflows/tests.yml` | GitHub Actions continuous integration workflow. |

## Continuous integration

GitHub Actions automatically runs the project's automated tests across Windows, macOS and Ubuntu, using Python 3.11, 3.12, 3.13 and 3.14.

The workflow also runs Ruff linting to check code quality and consistency.

