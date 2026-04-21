# Intelligent Leave Conflict Analyzer – SAP ABAP Capstone Project

**Student:** Balajee Pushkar  
**Roll Number:** 2306110  
**Degree / Branch:** B. Tech – Information Technology  
**Course:** SAP ABAP  
**Submission Deadline:** April 21, 2026  

---

## 📋 Project Overview

This capstone project implements an **Intelligent Leave Conflict Analyzer** using SAP ABAP. The system automatically detects overlapping employee leave schedules within departments and classifies them as **SAFE**, **RISKY**, or **CRITICAL** — transforming a simple leave tracking system into a decision-support tool for HR managers.

---

## 🎯 Problem Statement

In traditional leave management systems, employee leave data is stored without analyzing its impact on team availability. When multiple employees from the same department go on leave simultaneously, it leads to operational disruptions. HR managers must manually review records to find such conflicts — a time-consuming and error-prone process.

This system solves the problem by automatically detecting overlapping leaves, counting simultaneous absences per department, and classifying the risk level — all displayed through an interactive ALV report.

---

## ✨ Key Features

| Feature | Description |
|---------|-------------|
| 🔍 Dynamic Filtering | Filter by Employee ID, Date Range via Selection Screen |
| 🔁 Overlap Detection | Compares leave dates across employees in same department |
| 🚦 Risk Classification | Auto-classifies as SAFE / RISKY / CRITICAL |
| 📊 ALV Output | Interactive grid with sort, filter, export toolbar |
| ⚙️ Configurable Thresholds | Users can set RISKY and CRITICAL limits at runtime |

---

## 🛠️ Tech Stack

| Component | Details |
|-----------|---------|
| Language | ABAP (Advanced Business Application Programming) |
| SAP System | SAP ECC 6.0 / S/4HANA |
| DB Tables | PA2001 (Leave Records), PA0001 (Org Assignment), ZLEAVE (Custom) |
| SQL | Open SQL with LEFT JOIN |
| UI Component | CL_SALV_TABLE (ALV List Viewer) |
| Dev Tools | SE38, SE11 |
| Logic | Date overlap detection + nested LOOP with conditional classification |

---

## 📁 Repository Structure

```
Intelligent-Leave-Conflict-Analyzer/
│
├── Z_LEAVE_CONFLICT_ANALYZER.txt     ← Full ABAP source code (with comments)
├── Table_Structure_Definition.txt    ← ZLEAVE table + TY_LEAVE structure definition
├── 2306110_SAP_ABAP.pdf              ← Project report (8 pages)
└── README.md                         ← This file
```

---

## ⚙️ How to Run in SAP

### Step 1 – Create Custom Table (SE11)
1. Open **SE11** → Select "Database Table" → Enter `ZLEAVE` → Create
2. Add fields as per `Table_Structure_Definition.txt`
3. Set Technical Settings → Activate

### Step 2 – Create Report (SE38)
1. Open **SE38** → Enter `Z_LEAVE_CONFLICT_ANALYZER` → Create
2. Paste code from `Z_LEAVE_CONFLICT_ANALYZER.txt`
3. Activate (Ctrl+F3)

### Step 3 – Execute
1. Press **F8** to run
2. Enter Employee ID range, Date range
3. Set Risk Level (default: 2) and Critical Level (default: 3)
4. Click **Execute**

---

## 🔁 System Flow

```
User Input (Employee, Dept, Date Range)
        ↓
   Selection Screen
        ↓
   Data Retrieval (PA2001 LEFT JOIN PA0001)
        ↓
   Date Overlap Detection (Nested LOOP)
        ↓
   Count Employees on Leave per Dept/Day
        ↓
   Classification Logic
   ┌─────────────────────────────┐
   │ overlap >= CRIT → CRITICAL  │
   │ overlap >= RISK → RISKY     │
   │ otherwise     → SAFE        │
   └─────────────────────────────┘
        ↓
   ALV Output (CL_SALV_TABLE)
```

---

## 🔮 Future Enhancements

- Predictive analytics to forecast leave trends
- Email/notification alerts for CRITICAL conflicts
- Integration with SAP HR modules (OM, TM)
- Graphical dashboard using SAP Fiori / Analytics Cloud
- Color-coded ALV rows (red/yellow/green per status)

---

## 💼 Business Value

- Reduces manual HR effort in identifying leave conflicts
- Enables proactive workforce planning
- Prevents operational disruptions due to simultaneous absences
- Provides a scalable foundation for advanced HR analytics

---

*Individual project — all work is original. Submitted as part of KIIT SAP Training Program Capstone, April 2026.*
