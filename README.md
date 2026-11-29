# Semester-Zero-Project
Project source code and documentation.
# Semester Zero
### Student Attendance & Academic Management System

**Semester Zero** is a Python-based academic management system developed to simplify student record management, attendance tracking, attendance analysis, and related administrative operations.

The project uses a menu-driven interface and CSV-based data storage to provide an organised way of managing academic information and performing attendance-related operations.

---

## Project Objectives

- Simplify student and academic record management.
- Provide an organised attendance tracking system.
- Calculate and monitor student attendance percentages.
- Identify attendance-related discrepancies through auditing.
- Allow users to analyse attendance scenarios.
- Maintain records using structured CSV files.

## Key Features

### 1. Record Management
- Maintain and manage student records.
- Search for existing records.
- Access relevant academic information.

### 2. Attendance Management
- Mark and maintain student attendance.
- Allow teachers to record attendance.
- Support attendance status tracking.

### 3. Attendance Analysis
- Calculate attendance percentages.
- Identify students with attendance below the required threshold.
- Generate attendance-related insights.

### 4. Attendance Audit
- Review attendance records.
- Identify inconsistencies and potential discrepancies.
- Maintain a more reliable attendance record.

### 5. What-If Analysis
- Analyse hypothetical attendance scenarios.
- Calculate how future attendance sessions may affect overall attendance percentages.
- Estimate attendance requirements to reach a desired threshold.

### 6. Data Management
- Store information using CSV files.
- Retrieve and update records.
- Maintain data across program executions.

---

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| CSV | Data storage and management |

## Project Structure

```text
Semester-Zero/
│
├── semester_zero.py
├── README.md
├── .gitignore
│
├── students.csv
├── teachers.csv
├── users.csv
├── attendance.csv
│
└── other CSV data files
```

*The structure above is illustrative. Actual filenames depend on the project implementation.*

## Getting Started

### Prerequisites
- Python 3 installed on your system.
- All associated CSV data files.

### Installation

1. Clone the repository:

```bash
git clone YOUR_REPOSITORY_URL
```

2. Navigate to the project directory:

```bash
cd Semester-Zero
```

3. Run the Python program:

```bash
python semester_zero.py
```

*Replace the Python filename with the actual filename used in the repository.*

## Data Storage

The system uses CSV (Comma-Separated Values) files for persistent data storage.

These files maintain the records required by the application and should remain accessible to the main Python program.

## Team Members

| Name | Role |
|---|---|
| Member 1 | Development |
| Member 2 | Development |
| Member 3 | Testing |
| Member 4 | Documentation |

*Update the names and roles according to the actual project team.*

## Future Scope

- Improved user interface.
- Enhanced reporting and analytics.
- Additional administrative functionalities.
- More advanced data management and validation.

---

**Project Type:** Academic / Software Development

**Language:** Python

**Data Storage:** CSV

**Purpose:** Semester Project
