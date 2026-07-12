# Encapsulation Smart Door System

## Overview

This repository contains a solution to the **Smart Door Access System for UMaT**
case study activity, assigned in Week 1 of the OOP course with Dr. Cobbinah.

**Scenario:** The Dean of ORIC, UMaT, requested a smart door access system for
admin staff. Each staff member has an access code that must be protected from
direct modification.

## Task Summary

The activity required building a `Staff` class that demonstrates
**encapsulation** in Python, with the following features:

- A **public attribute**, `s_name`, for the staff member's name.
- A **private attribute**, `__access_code`, that cannot be accessed or
  modified directly from outside the class.
- Methods to:
  - View the access code — restricted to **authorized users only**.
  - Update the access code — only after **validating its length**.
  - Display staff information.
- Use of the **`@property` decorator** to manage the access code through a
  getter and setter, instead of traditional `get_` / `set_` methods.

## Files

- `staff.ipynb` — Jupyter notebook containing the `Staff` class definition
  plus a step-by-step demo showing:
  - An unauthorized view attempt being denied.
  - An authorized view succeeding.
  - A valid access code update (6 characters).
  - An invalid update attempt being rejected.

## How to Run

Open `staff.ipynb` in Jupyter Notebook / JupyterLab and run all cells:

```bash
jupyter notebook staff.ipynb
```

## Author

Solution developed as part of the OOP with Dr. Cobbinah course.
Collaborator: **MatthewCobbinah**
