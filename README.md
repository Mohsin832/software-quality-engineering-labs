# Software Testing and Quality Assurance Lab Manual

- **Name:** Muhammad Mohsin
- **Roll Number:** CSC-23S-313
- **Subject:** Software Testing and Quality Assurance Lab
- **Instructor:** Sir Hassan Raza

---

## Project Overview

This repository contains the complete lab manual code and output screenshots for **7 Software Testing & Quality Assurance (SQE) labs** (**41 Python scripts** and **91 PNG output screenshots**). Each lab folder contains only its Python implementations (`Tasks/`, `Exercises/`, and `ExecutionSupport/` in Lab 02) and captured browser screenshots (`Output/screenshots/`).

### Lab Summary

| Lab                | Topic                             | Python Files | Screenshots | Highlights                                                                                           |
| ------------------ | --------------------------------- | -----------: | ----------: | ---------------------------------------------------------------------------------------------------- |
| [`Lab-01`](Lab-01) | Browser Launch & Navigation       |            6 |          10 | Chrome launch, multi-site navigation, history (`back`/`forward`), refresh verification               |
| [`Lab-02`](Lab-02) | Defect Life Cycle & Bug Reporting |            8 |          29 | SauceDemo exploratory testing, defect classification, severity/priority, triage & checkout challenge |
| [`Lab-03`](Lab-03) | Interacting with Form Elements    |            6 |          11 | Text inputs, checkboxes, radio buttons, registration form basics, and dropdown selection             |
| [`Lab-04`](Lab-04) | Handling Alerts and Pop-ups       |            6 |           9 | JavaScript simple alerts, confirm dialogs (OK/Cancel), and prompt verification                       |
| [`Lab-05`](Lab-05) | Waiting Mechanisms (Basic)        |            4 |           5 | Implicit vs. explicit waits (`WebDriverWait` & `expected_conditions`) on dynamic buttons             |
| [`Lab-06`](Lab-06) | Taking Screenshots                |            6 |          17 | Full-viewport screenshots, element screenshots, and timestamped failure captures (`unittest`)        |
| [`Lab-07`](Lab-07) | Form Validation using Selenium    |            5 |          10 | Required fields, email validation, phone input validation, and password confirmation                 |

### Quick Start

1. Ensure **Python 3.10+** and **Google Chrome** are installed, with `selenium` available (`pip install selenium`).
2. Run any script individually from the repository root (without `-O` so assertions stay enabled):

```bash
python Lab-01/Tasks/Task-03/task_03_three_websites.py
```
