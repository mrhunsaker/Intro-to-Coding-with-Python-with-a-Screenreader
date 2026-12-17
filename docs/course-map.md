# Curriculum map

This course is a beginner-level introduction to computer science with Python for students who use screen readers. Its root course definition emphasizes text-based output, console interaction, keyboard-driven tools, and screen-reader-readable code and error messages. Graphical turtle exercises are intentionally replaced with text-based alternatives.

## Learning environment

The course definition identifies the following tools:

- Python 3;
- Visual Studio Code;
- a screen reader such as NVDA, JAWS, or VoiceOver;
- Microsoft's Python extension and Pylance;
- optional extensions for indentation and code execution.

The course recommends enabling VS Code's screen-reader mode, using its Accessible View, and navigating reported problems through the editor's error navigation. Use the lesson-specific setup instructions as the authority for exact installation steps.

## How the course is organized

The course is stored as VS Code for Education course YAML. The root `index.yml` identifies the course, learning level, target audience, prerequisites, accessibility approach, and references. Each `unitN/index.yml` describes a unit and links to lesson indexes; each lesson index links to one or more lesson-part YAML files.

The numbered folder names are structural identifiers. Read the title in each YAML index rather than inferring the topic from the folder number. For example, `unit1/index.yml` is titled **Unit 0: Setting Up Your Accessible Python Development Environment**, and its first lesson covers installing Python and Visual Studio Code.

## Recommended study workflow

1. Open the course in the supported VS Code for Education environment or inspect the YAML lesson files directly.
2. Complete the environment setup before beginning programming exercises.
3. Read the lesson text and code examples in order.
4. Type and run examples in the integrated terminal; do not rely on visual-only output.
5. Change one value or statement at a time and rerun the example.
6. Practice reading tracebacks, identifying the file/line/exception, and correcting the underlying issue.
7. Keep completed exercises separate from experiments so that working examples remain available.

## Accessibility principles

The curriculum prioritizes explicit indentation explanations, meaningful identifiers, explanatory comments/docstrings, textual output, and instructions that do not depend on mouse gestures or visual positioning. Python indentation is syntactic: use consistent four-space indentation and learn to identify block boundaries through editor navigation and careful code formatting.

The curriculum draws on John Zelle's *Python Programming: An Introduction to Computer Science* and Eric Matthes' *Python Crash Course* (3rd edition), as stated in the course definition. Consult the original books for their full explanations and licensing terms.

[Course source](https://github.com/mrhunsaker/Intro-to-Coding-with-Python-with-a-Screenreader) · [Course index](https://github.com/mrhunsaker/Intro-to-Coding-with-Python-with-a-Screenreader/blob/main/index.yml)

## Unit sequence

The current course index contains these unit-level sections (folder numbers are one-based implementation IDs; the displayed titles are the curriculum titles):

1. **Unit 0 — Setting Up Your Accessible Python Development Environment**
2. **Unit 1 — Foundations of Computing and Getting Started with Python**
3. **Unit 2 — Writing Simple Programs and Numeric Computations**
4. **Unit 3 — Control Flow: Decisions and Loops**
5. **Unit 4 — Data Structures: Lists and Dictionaries**
6. **Unit 6 — Functions**
7. **Unit 7 — Classes and Object-Oriented Programming**
8. **Unit 8 — Files and Exceptions**
9. **Unit 9 — Testing Your Code and Introduction to Data Analysis**
10. **Unit 10 — Project-Based Learning: Building Text-Based Applications**
11. **Unit 11 — Capstone Project: Accessible Personal Data Manager**
12. **Supplemental Lessons**
13. **Comprehensive Proofreading Evaluation**
14. **Independent Practice and Assessment**
15. **Appendix A — Python for Scientific Calculation and Basic Data Visualization**

The unit titles above reflect the YAML indexes currently retrievable from the repository. Folder numbering and displayed unit numbering do not align perfectly, and one unit index was not available during this inspection; use the course's root `index.yml` and each folder's `index.yml` as the definitive sequence when opening lessons.
