# Software Testing and Quality Assurance Lab Manual

- **Name:** Muhammad Mohsin
- **Roll Number:** CSC-23S-313
- **Subject:** Software Testing and Quality Assurance Lab
- **Instructor:** Sir Hassan Raza

---

## Project Overview

This repository contains the complete lab manual solutions, Selenium automation scripts, manual testing worksheets, and recorded output reports for **7 Software Testing & Quality Assurance (SQE) labs** (**39 primary Python scripts** across `Tasks/` and `Exercises/`, plus supporting resources).

### Lab Summary

| Lab                          | Topic                             | Tasks | Exercises | Highlights                                                                                                             |
| ---------------------------- | --------------------------------- | ----: | --------: | ---------------------------------------------------------------------------------------------------------------------- |
| [`Lab-01`](Lab-01/README.md) | Browser Launch & Navigation       |     6 |         0 | Chrome launch, multi-site navigation, history (`back`/`forward`), refresh verification                                 |
| [`Lab-02`](Lab-02/README.md) | Defect Life Cycle & Bug Reporting |     4 |         2 | SauceDemo exploratory testing, defect classification, severity/priority, CSV/JSON reports, triage & checkout challenge |
| [`Lab-03`](Lab-03/README.md) | Interacting with Form Elements    |     6 |         0 | Text inputs, checkboxes, radio buttons, registration form basics, and dropdown selection                               |
| [`Lab-04`](Lab-04/README.md) | Handling Alerts and Pop-ups       |     3 |         3 | JavaScript simple alerts, confirm dialogs (OK/Cancel), and prompt verification                                         |
| [`Lab-05`](Lab-05/README.md) | Waiting Mechanisms (Basic)        |     2 |         2 | Implicit vs. explicit waits (`WebDriverWait` & `expected_conditions`) on dynamic buttons                               |
| [`Lab-06`](Lab-06/README.md) | Taking Screenshots                |     3 |         3 | Full-viewport screenshots, element screenshots, and automatic timestamped failure captures (`unittest`)                |
| [`Lab-07`](Lab-07/README.md) | Form Validation using Selenium    |     3 |         2 | Required fields, email validation, phone input validation, and password confirmation                                   |

### Repository Structure

- **`Lab-01/` – `Lab-07/`**: Individual lab folders containing `Tasks/`, `Exercises/` (where applicable), `Output/` (`results/` and `screenshots/`), and lab-specific `README.md` guides.
  - `Lab-02/Templates/` & `Lab-02/ExecutionSupport/`: Blank CSV/Markdown worksheets and automated local exploration/checkout scripts.
  - `Lab-07/Resources/password_confirmation_form.html`: Local HTML practice form for Lab 07 Task 3.
- **`Output_Reports/`**: Compiled lab evidence ([`All_Lab_Outputs.pdf`](Output_Reports/All_Lab_Outputs.pdf)), lab overview sheets (`Lab_Overviews/`), per-task terminal/screenshot cards (`Task_Cards/`), raw logs (`Evidence/`), and index manifests ([`execution_manifest.json`](Output_Reports/execution_manifest.json), [`rendered_index.json`](Output_Reports/rendered_index.json)).

### Quick Start

1. Ensure **Python 3.10+** and **Google Chrome** are installed, with `selenium` available (`pip install selenium`).
2. Run any script individually from the repository root, for example:

```bash
python Lab-01/Tasks/Task-03/task_03_three_websites.py
python Lab-07/Tasks/Task-03/task_03_password_confirmation.py
```

> **Note:** Run scripts one at a time without `-O` so verification assertions stay enabled. See each lab's `README.md` or [`Output_Reports/README.md`](Output_Reports/README.md) for task-specific flags and execution notes.
