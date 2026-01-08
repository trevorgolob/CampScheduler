# Camp Staff Scheduler

The goal of this project is to create a scheduling program that pairs employees (called **Staph**) with shifts.

---

## Overview

```
┌────────────────────────────────────────────────────────────────────────────┐
│                           SCHEDULING SYSTEM                                │
├────────────────────────────────────────────────────────────────────────────┤
│                                                                            │
│   ┌─────────────┐                              ┌─────────────              │
│   │   STAPH     │                              │   SHIFTS    │             │
│   │   (CSV)     │                              │   (CSV)     │             │
│   └──────┬──────┘                              └──────┬──────┘             │
│          │                                            │                    │
│          ▼                                            ▼                    │
│   ┌─────────────────────────────────────────────────────────────┐          │
│   │                    SCHEDULER ENGINE                         │          │
│   │  ┌─────────────────────────────────────────────────────┐    │          │
│   │  │  Constraints:                                       │    │          │
│   │  │  • Certifications match (multiple supported)        │    │          │
│   │  │  • No time conflicts (overlapping shifts)           │    │          │
│   │  │  • Gender balance (if required)                     │    │          │
│   │  │  • Minimum returners met                            │    │          │
│   │  │  • Aversions respected                              │    │          │
│   │  │  • Special assignments honored                      │    │          │
│   │  └─────────────────────────────────────────────────────┘    │          │
│   └──────────────────────────┬──────────────────────────────────┘          │
│                              │                                             │
│                              ▼                                             │
│   ┌─────────────────────────────────────────────────────────────┐          │
│   │                      OUTPUT CSVs                            │          │
│   │     • Staph Schedules    • Shift Assignments                │          │
│   └─────────────────────────────────────────────────────────────┘          │
│                                                                            │
└────────────────────────────────────────────────────────────────────────────┘
```

---

## Data Model

### Staph (Staff Member)

Each Staph has the following fields associated with it:

| Field | Description |
|-------|-------------|
| **Certifications** | Which certifications the Staph has. Some shifts require that only employees having these certifications can be assigned to them. |
| **Returner** | Boolean indicating if this is a returning staff member. Some shifts require a certain number of returners. |
| **Year** | What year of college the student is in. *Currently ignored.* |
| **Sex** | The sex of the employee. Some shifts require a gender balance. |
| **Special Shifts Assigned** | Which special shifts the employee has been assigned. They are required to be on these shifts. |
| **Special Shifts Unassigned** | Shifts the employee has indicated a preference for but has not been assigned to yet. |
| **Aversions** | Other employees that this employee should not be assigned to shifts with. |
| **Off Day** | A specific shift assignment for the employee's day off. |
| **Dinner Head** | A specific shift assignment for dinner duty. |

```
┌──────────────────────────────────────────┐
│               STAPH                      │
├──────────────────────────────────────────┤
│  name: string                            │
│  certifications: [string]                │
│  returner: boolean                       │
│  year: int                               │
│  sex: "M" | "F"                          │
│  special_shifts_assigned: [string]       │
│  special_shifts_unassigned: [string]     │
│  aversions: [staph_name]                 │
│  off_day: shift_id                       │
│  dinner_head: shift_id                   │
└──────────────────────────────────────────┘
```

---

### Shift

Shifts are **recurring weekly** — each shift occurs on the same day and time every week.

Each Shift has the following fields:

| Field | Description |
|-------|-------------|
| **Day** | Day of the week (Monday, Tuesday, etc.). Can use abbreviations (Mon, Tue). |
| **Start Time** | When the shift begins (HH:MM format, e.g., "09:00"). |
| **End Time** | When the shift ends (HH:MM format, e.g., "11:00"). |
| **Number of Employees** | The number of employees that need to be assigned to this shift. |
| **Gender Balance** | Boolean — if true, the shift requires roughly the same number of males and females. |
| **Number of Returners** | The minimum number of Staph with the returner flag set to true to be assigned to this shift. |
| **Certifications** | If not none, all Staph assigned must have ALL of these certifications. Multiple certs are pipe-separated (e.g., `Ropes\|First Aid`). |
| **Kids Group** | The kids group associated with this shift (if applicable). |

> **Time Conflict Rule**: A staph cannot be assigned to two shifts that occur on the **same day** with **overlapping times**.

```
┌──────────────────────────────────────────┐
│               SHIFT                      │
├──────────────────────────────────────────┤
│  shift_id: string                        │
│  shift_name: string                      │
│  day: string (Monday-Sunday)             │
│  start_time: time (HH:MM)                │
│  end_time: time (HH:MM)                  │
│  num_employees: int                      │
│  gender_balance: boolean                 │
│  min_returners: int                      │
│  certifications_required: [string]       │
│  kids_group: string | null               │
└──────────────────────────────────────────┘
```

---

## Constraint Hierarchy

The scheduler must satisfy constraints in the following priority order:

```
    HARD CONSTRAINTS (must be satisfied)
    ════════════════════════════════════
    1. Certifications must match shift requirements (ALL required certs)
    2. Special Shifts Assigned must be honored
    3. Aversions must be respected (no conflicting pairs)
    4. No time conflicts (staph cannot be on overlapping shifts)
    5. Number of employees must be met

    SOFT CONSTRAINTS (should be satisfied)
    ════════════════════════════════════
    6. Gender balance (when required)
    7. Minimum returners met
    8. Special Shifts Unassigned preferences
```

---

## Workflow

The scheduling process follows three steps (see `scheduler.ipynb`):

### Step 1: Load Data
Load Shifts and Staph from CSV files into the program.

### Step 2: Assign Staph to Shifts
Run the scheduling algorithm with the defined constraints.

### Step 3: Export Results
Export Staph schedules and Shift assignments to CSV files.

---

## Usage

```bash
# 1. Prepare your input CSV files:
#    - staph.csv (list of all staff members and their attributes)
#    - shifts.csv (list of all shifts and their requirements)

# 2. Open the Jupyter notebook
jupyter notebook scheduler.ipynb

# 3. Run all cells in order

# 4. Check output CSV files for results
```

---

## Future Improvements

- [ ] Implement Year-based assignment preferences
- [ ] Add visualization of schedule output
- [x] ~~Support for shift time conflicts~~ ✓ Implemented
- [x] ~~Weekly recurring shifts (day + time)~~ ✓ Implemented
- [ ] Web interface for data entry
- [ ] Optimization scoring to measure schedule quality

---

## License

*Add license information here*
