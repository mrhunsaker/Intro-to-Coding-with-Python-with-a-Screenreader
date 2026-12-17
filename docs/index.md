# Introduction to Coding with Python with a Screen Reader

A learning resource for people learning Python while using a screen reader. The repository contains a course definition and lesson content organized as VS Code for Education YAML files.

[Browse the repository and lesson files](https://github.com/mrhunsaker/Intro-to-Coding-with-Python-with-a-Screenreader)

## Learning approach

Keep lesson text, source code, and the Python interpreter available together. Read the explanation, type or inspect the example, run it, and change one element at a time to observe the result.

The course emphasizes:

- meaningful file and folder names;
- short code examples with explanatory comments;
- explicit descriptions of expected input and output;
- keyboard-operable editor and terminal workflows;
- error messages that can be navigated and reviewed as text;
- avoiding instructions that rely on color, spatial layout, or mouse-only actions.

These are instructional principles, not a claim that every third-party editor or terminal has identical accessibility behavior.

## Learning environment

The course definition identifies Python 3, Visual Studio Code, a screen reader such as NVDA, JAWS, or VoiceOver, Microsoft's Python extension, and Pylance. Follow the lesson-specific setup instructions for exact installation and configuration steps.

For a new project, use a virtual environment rather than installing packages into the system Python:

```bash
python -m venv .venv
# Windows PowerShell:
.venv\\Scripts\\Activate.ps1
# macOS/Linux:
source .venv/bin/activate
python -m pip install --upgrade pip
```

## Suggested learning sequence

1. Confirm Python can be launched from a terminal.
2. Complete the accessible development-environment setup lesson.
3. Run each example before modifying it.
4. Read tracebacks from the beginning and identify the file, line, and exception.
5. Make one small change, rerun, and compare the output.
6. Save working examples separately from experiments.

## Course structure

The root `index.yml` identifies the course, audience, prerequisites, accessibility approach, and references. Each `unitN/index.yml` describes a unit and links to lesson indexes; each lesson index links to one or more lesson-part YAML files. Folder numbers are structural identifiers; use the displayed titles in the YAML files to determine lesson order.

- [Curriculum map and study workflow](course-map.md)
- [Course definition](https://github.com/mrhunsaker/Intro-to-Coding-with-Python-with-a-Screenreader/blob/main/index.yml)
- [Lesson source tree](https://github.com/mrhunsaker/Intro-to-Coding-with-Python-with-a-Screenreader/tree/main)
