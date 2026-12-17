# Introduction to Coding with Python with a Screen Reader

This repository is intended as a learning resource for people learning Python while using a screen reader. The documentation site provides an accessible place to organize lesson material and link learners to the source files.

[Browse the repository and lesson files](https://github.com/mrhunsaker/Intro-to-Coding-with-Python-with-a-Screenreader)

## Learning approach

The most useful way to work through a coding lesson is to keep the lesson text, source code, and Python interpreter available together. Read the explanation, type or inspect the example code, run it, and then change one element at a time to observe the result.

A screen-reader-oriented workflow benefits from:

- meaningful file and folder names;
- short code examples with explanatory comments;
- explicit descriptions of expected input and output;
- keyboard-operable editor and terminal workflows;
- errors reported as text that can be navigated and reviewed;
- avoiding reliance on color, spatial layout, or mouse-only instructions.

These are documentation and learning principles, not a claim that every third-party editor or terminal has identical accessibility behavior.

## Suggested learning sequence

1. Confirm that Python is installed and that the interpreter can be launched from a terminal.
2. Open the repository's introductory lesson and follow its setup instructions.
3. Run each example before modifying it.
4. Read error messages from the beginning; identify the file, line number, and exception type.
5. Make a small change, rerun the program, and compare the output.
6. Save working examples separately from experiments so that a later lesson can start from a known-good state.

## Python environment

Use the Python version and installation method specified by the lesson being followed. If a lesson uses third-party packages, install them into a project-specific virtual environment rather than changing the system Python installation.

A typical virtual-environment workflow is:

```bash
python -m venv .venv
# Windows PowerShell:
.venv\Scripts\Activate.ps1
# macOS/Linux:
source .venv/bin/activate
python -m pip install --upgrade pip
```

The repository's current root README was not available during preparation of this page, so package-specific requirements and lesson order are intentionally not guessed. The source repository remains authoritative for the current lesson files.

## Curriculum guide

- [Course map and learning workflow](course-map.md)
- [Course definition](https://github.com/mrhunsaker/Intro-to-Coding-with-Python-with-a-Screenreader/blob/main/index.yml)


## Curriculum guide

- [Course map and learning workflow](course-map.md)
- [Course definition](https://github.com/mrhunsaker/Intro-to-Coding-with-Python-with-a-Screenreader/blob/main/index.yml)
