# Documentation & Coding Standards

To maintain a cohesive ecosystem across 100+ repositories, all content must adhere to these standards.

## 1. The 14-Section Format

Every main lesson `README.md` must contain exactly these 14 sections in order:
1. Problem Statement
2. Business Context
3. Why This Matters
4. Dataset
5. Step-by-Step Solution
6. Alternative Solutions
7. AI-assisted Solution
8. Common Mistakes
9. Interview Questions
10. Practice Exercises
11. Advanced Challenge
12. References
13. Cheat Sheet
14. Summary

## 2. Python Code Standards

- **Style:** PEP 8 compliant.
- **Type Hints:** Required for all function arguments and return types.
- **Docstrings:** Use Google Style docstrings for all classes and functions.
- **Formatting:** We recommend formatting with `black` and linting with `ruff`.

## 3. Jupyter Notebooks

- **Clear Outputs:** Before committing, clear all notebook cell outputs to prevent bloating the Git history, unless the output is essential for a specific visual tutorial.
- **Markdown Context:** Every code cell should be preceded by a Markdown cell explaining what the code does and why.

## 4. Markdown Style

- Use `##` for main sections and `###` for subsections.
- Use tables for comparing options or summarizing metrics.
- Code blocks must specify the language (e.g., ````python ````).
