# python-capstone
# 🏠 Hostel Room Allocation and Complaint Tracker

A menu-driven Python application that helps hostel administrators manage student records, analyse room occupancy, track complaints and generate graphical reports.

**Python Capstone Mini Project** · Programming for Problem Solving Using Python (CSE101)
B.Sc. (Hons.) Data Science · K.R. Mangalam University, Gurugram

| | |
|---|---|
| **Submitted by** | Piyush Yadav (Roll No. 2601840003, Section A) |
| **Submitted to** | Miss Jyoti Yadav |
| **Academic year** | 2026–2027 |

---

## 📌 Overview

Managing hostel rooms, student information and complaints manually is slow and error-prone. This project loads a sample dataset of 150 records with Pandas and provides a simple console menu to view students, check room availability, manage complaints and produce charts and reports.

**Built with:** Python · Pandas · NumPy · Matplotlib · Seaborn · Pathlib

## 🎯 Objectives

- Maintain student information
- Analyse hostel room occupancy and identify available beds
- Maintain and track student complaints, and update their status
- Summarise complaints by category, status and priority
- Calculate average complaint resolution time
- Generate graphs and export analytical reports

## ✨ Features (Menu Options)

| Option | Feature |
|---|---|
| 1 | Display student details |
| 2 | Search a student by student ID |
| 3 | Room allocation analysis (capacity, occupied and available beds) |
| 4 | Display complaint records |
| 5 | Search complaints by student |
| 6 | Update complaint status (written back to the CSV) |
| 7 | Complaint statistics by category, status and priority |
| 8–10 | Generate graphs (Matplotlib and Seaborn), including the complaint status chart |
| 11 | Export CSV report and show an insights summary |

The main menu runs in a `while` loop until the user chooses to exit. Invalid menu choices, unknown student IDs and unknown record IDs show an error message instead of stopping the program.

## 📂 Project Structure

```
.
├── hostel_tracker.py                                        # Main application
├── hostel_room_allocation_complaint_tracker_150_records.csv # Dataset
├── reports/                                                 # Exported reports (auto-created)
├── graphs/                                                  # Generated graphs (auto-created)
└── README.md
```

## 🗃️ Dataset

A synthetic dataset of **150 records and 18 columns**, covering **95 rooms** in hostel Blocks A, B and C, with complaints reported between **2026-08-01** and **2026-11-08**. There are no duplicate record IDs; the only missing values are in `date_resolved` (73 records), which belong to complaints not yet resolved.

| Column | Description |
|---|---|
| `record_id` | Unique record identification |
| `student_id` | Student identification |
| `student_name` | Name of student |
| `course` | Academic course |
| `year_of_study` | Current academic year |
| `room_id` | Hostel room identification |
| `room_type` | Single, Double or Triple |
| `room_capacity` | Maximum room capacity |
| `occupied_beds` | Occupied beds |
| `available_beds` | Available beds |
| `allocation_status` | Room allocation status |
| `complaint_category` | Type of complaint |
| `complaint_description` | Complaint details |
| `priority` | Low, Medium or High |
| `date_reported` | Complaint reporting date |
| `complaint_status` | Current complaint status |
| `assigned_to` | Responsible department |
| `date_resolved` | Complaint resolution date |

## ⚙️ Installation and Usage

1. Clone the repository and move into it:
   ```bash
   git clone <your-repo-url>
   cd <your-repo-folder>
   ```
2. Install the required libraries:
   ```bash
   pip install pandas numpy matplotlib seaborn
   ```
3. Make sure the CSV dataset is in the same folder as `hostel_tracker.py`, then run:
   ```bash
   python hostel_tracker.py
   ```
4. Choose an option from the menu. Graphs are saved in `graphs/` and reports in `reports/`.

## 📊 Key Findings

| Measure | Result |
|---|---|
| Total records / unique students | 150 / 150 |
| Unique rooms | 95 (Single 19, Double 50, Triple 26) |
| Total bed capacity | 212 |
| Occupied / available beds | 160 / 70 |
| Resolved complaints | 77 (51.3%) |
| Unresolved complaints (Open, In Progress, On Hold) | 73 (48.7%) |
| High / Medium / Low priority | 32 / 66 / 52 |
| Average resolution time | 3.75 days (median 4, fastest 1, slowest 7) |
| Most complaints by category | Electrical (24) |
| Most complaints by block | Block C (55) |

> **Note:** Some rooms appear in more than one record with different occupied-bed values, so bed totals use the maximum recorded per room and should be treated as approximate.

### Complaints by status

| Status | Complaints | Share |
|---|---|---|
| Resolved | 77 | 51.3% |
| Open | 34 | 22.7% |
| In Progress | 31 | 20.7% |
| On Hold | 8 | 5.3% |

## 📈 Visualisations

### Room Occupancy Distribution
160 beds are occupied and 70 are available across 95 rooms (69.6% vs 30.4%).

![Room Occupancy Distribution](graphs/room_occupancy.png)

### Complaints by Category
Electrical complaints are the most frequent (24); Furniture has the fewest (14).

![Complaints by Category](graphs/complaints_by_category.png)

### Complaints by Hostel Block
Block C has the most complaints (55), followed by Block B (49) and Block A (46).

![Complaints by Hostel Block](graphs/complaints_by_blocks.png)

### Complaint Priority Distribution
Medium priority is the largest share (44.0%), then Low (34.7%) and High (21.3%).

![Complaint Priority Distribution](graphs/complaint_by_priority.png)

### Average Resolution Time by Category
Furniture takes longest (about 4.9 days); Security is resolved fastest (about 3.1 days).

![Average Resolution Time](graphs/average_resolution_time.png)

## 🧠 Python Concepts Applied

- **Fundamentals:** variables, `while` loop, `if-elif-else`, `break`, `return`, input cleaning with `strip()` / `upper()`, modular functions
- **Data structures:** lists (`tolist()`), dictionaries (status menu mapping), frequency counting with `value_counts()`, grouping with `groupby()` and `agg()`
- **File and error handling:** CSV read/write, input validation, date parsing with `pd.to_datetime(errors="coerce")`, folder creation with `pathlib`
- **Data processing:** Pandas, NumPy, Matplotlib, Seaborn

## ✅ Advantages and Limitations

**Advantages:** easy menu-driven interface, organised records, fast searching, automated graphs, CSV storage and report export.

**Limitations:** uses a sample dataset rather than a live database, has no login interface, analyses existing allocations instead of a live booking workflow, and runs only as a local application.

## 🚀 Future Scope

- Administrator login and authentication
- Automatic room allocation with capacity validation
- New student and new complaint registration
- Tkinter graphical interface
- MySQL database integration
- Email notifications for complaint updates
- Real-time hostel management dashboard
- Object-oriented design (`Student`, `Room`, `Complaint` classes)

## 🏁 Conclusion

The project shows how Python can turn raw hostel records into useful information. About half of all complaints are resolved, with an average resolution time of 3.75 days, while Electrical issues and Block C need the most attention.

---

*K.R. Mangalam University, School of Engineering and Technology, Gurugram – 122001, India*
