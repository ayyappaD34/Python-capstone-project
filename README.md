# 📊 Python Fundamentals Capstone Project

## Overview

This project demonstrates core data analysis skills using **Python, Pandas, and NumPy**.
The objective is to clean, transform, and analyze multiple datasets related to employee projects, then derive meaningful insights through structured tasks.

The project follows 10 sequential tasks including:

* Data creation and storage
* Data cleaning (handling missing values)
* Data transformation
* Data merging
* Feature engineering
* Filtering and aggregation

---

## 📁 Dataset Description

### Employee Data

| Column | Description        |
| ------ | ------------------ |
| ID     | Unique employee ID |
| Name   | Full name          |
| Gender | M/F                |
| City   | Location           |
| Age    | Age                |

### Seniority Data

| Column            | Description                       |
| ----------------- | --------------------------------- |
| ID                | Employee ID                       |
| Designation Level | Role level (1 highest → 4 lowest) |

### Project Data

| Column  | Description                 |
| ------- | --------------------------- |
| ID      | Employee ID                 |
| Project | Project name                |
| Cost    | Project cost                |
| Status  | Finished / Ongoing / Failed |

---

## ⚙️ Tech Stack

* Python 3.x
* Pandas
* NumPy
* Jupyter Notebook

---

## 🚀 Tasks Performed

### Task 1 — Data Creation

* Created 3 DataFrames:

  * Employee
  * Seniority
  * Project
* Exported them as `.csv`

---

### Task 2 — Missing Value Handling

* Identified missing values in `Cost`
* Replaced using **running average (FOR loop)**

**Example:**

* Missing cost at row → replaced with mean of previous rows
* Ensures sequential dependency handling

---

### Task 3 — Data Transformation

* Split `Name` into:

  * First Name
  * Last Name
* Dropped original column

---

### Task 4 — Data Integration

* Merged all datasets into a single dataframe (`Final`)

---

### Task 5 — Feature Engineering

* Added `Bonus` column:

  * 5% of cost if project is **Finished**
  * Otherwise 0

---

### Task 6 — Business Rules (Demotion)

* Reduced designation level for failed projects
* Removed employees with designation level > 4

---

### Task 7 — Data Cleaning

* Added titles:

  * Male → Mr.
  * Female → Mrs.
* Dropped `Gender` column

---

### Task 8 — Promotion Logic

* Increased designation level for employees aged > 29

---

### Task 9 — Aggregation

* Calculated total project cost per employee

**Output:**

* ID
* First Name
* Total Cost

---

### Task 10 — Filtering

* Extracted employees where city contains letter **"o"**

---

## 📊 Key Learnings

* Data cleaning using Pandas
* Handling missing values using loops vs vectorization
* Data merging strategies
* Conditional transformations with NumPy
* GroupBy aggregation
* Real-world business rule simulation

---

## 📂 Project Structure

```
📦 Python-Capstone-Project
 ┣ 📜 Python_Capstone_Project.ipynb
 ┣ 📜 Employee.csv
 ┣ 📜 Project.csv
 ┣ 📜 Seniority.csv
 ┣ 📜 README.md
```

---

## ▶️ How to Run

1. Clone the repository:

```bash
git clone https://github.com/your-username/python-capstone-project.git
```

2. Navigate into the project:

```bash
cd python-capstone-project
```

3. Open Jupyter Notebook:

```bash
jupyter notebook
```

4. Run all cells:

```
Kernel → Restart & Run All
```

---

## ⚠️ Notes

* Ensure all CSV files are in the same directory as the notebook
* Notebook must be executed fully to display outputs
* Missing values are handled using iterative logic (not built-in shortcuts)

---

