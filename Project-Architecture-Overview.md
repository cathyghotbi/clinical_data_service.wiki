Here is the **architecture flow of the whole project**, explained simply and visually. This shows **how data moves through the system** and how the files fit together.

---

# Project Architecture Overview

The project follows a common **layered architecture** used in many web applications.

```
           User / Doctor
                 │
                 ▼
           Web Layer (Flask)
          doctor_view.py
                 │
                 ▼
           Service Layer
        doctor_service.py
                 │
                 ▼
            Model Layer
        patient.py   disease.py
                 │
                 ▼
           Database Layer
            database.py
                 │
                 ▼
             SQLite DB
           patients.db
```

Each layer has a **specific responsibility**, which makes the code easier to maintain and test.

---

# 1. Database Layer

**File:** `database.py`

This layer is responsible for:

* Creating database tables
* Opening database connections
* Managing which database is used (production vs test)

Everything that interacts directly with **SQLite** goes through this layer.

Important responsibilities:

* `create_tables()` → creates the `patients` and `diseases` tables
* `get_connection()` → returns a database connection

All other parts of the system rely on this layer to **access the database safely**.

---

# 2. Model Layer

**Files:**

* `patient.py`
* `disease.py`

This layer contains functions that **insert or modify data in the database**.

Think of this layer as **database operations for specific entities**.

### `patient.py`

Handles operations related to **patients**.

Main function:

```
insert_patient(patient)
```

This inserts or updates a patient record.

---

### `disease.py`

Handles operations related to **diseases linked to patients**.

Main function:

```
insert_disease(patient_id, disease_name)
```

This inserts a disease for a patient but avoids duplicates.

---

# 3. Service Layer

**File:** `doctor_service.py`

The service layer contains the **business logic**.

Instead of controllers or UI code directly querying the database, they call service functions.

Example function:

```
get_patient_diseases_by_name(patient_name)
```

This function:

1. Looks up the patient
2. Joins `patients` and `diseases` tables
3. Returns the disease list

This layer **separates logic from the UI**.

---

# 4. Data Import Layer

**File:** `csvloader.py`

This file loads **external data** into the system.

Flow:

```
CSV file
   │
   ▼
csvloader.py
   │
   ▼
insert_patient()
insert_disease()
```

It:

1. Reads rows from the CSV
2. Inserts patients
3. Inserts diseases for each patient

This makes it easy to **import datasets into the database**.

---

# 5. Web Layer (Controller + View)

**File:** `doctor_view.py`

This layer is the **Flask web application**.

It provides:

* API endpoints
* A small web interface

Routes:

```
/                       → HTML page
/patients               → list of patient names
/patients/<name>/diseases → diseases for a patient
```

Flow example when a doctor uses the website:

```
Doctor selects patient
        │
        ▼
Flask route receives request
        │
        ▼
doctor_service.get_patient_diseases_by_name()
        │
        ▼
Database queried
        │
        ▼
Diseases returned as JSON
        │
        ▼
Browser displays diseases
```

---

# 6. Application Entry Point

**File:** `main.py`

This script initializes the system.

Steps executed:

```
1. Create database tables
2. Load CSV data
3. Print confirmation
```

So running:

```
python main.py
```

will populate the database with patients from `patients.csv`.

---

# 7. Testing Layer

The project includes **automated tests**.

Files:

```
test_database.py
test_models.py
test_services.py
```

They verify that:

| Test File          | What It Tests                        |
| ------------------ | ------------------------------------ |
| `test_database.py` | Tables exist and constraints work    |
| `test_models.py`   | Patient and disease insert functions |
| `test_services.py` | Service logic retrieving diseases    |

All tests use the **test database** (`test_patients.db`) to avoid affecting real data.

Flow during tests:

```
Test starts
   │
   ▼
Test database created
   │
   ▼
Tables created
   │
   ▼
Test operations executed
   │
   ▼
Assertions verify correctness
```

---

# Complete Data Flow Example

Example: **Doctor selects "John Doe" in the web interface**

```
Browser (JavaScript)
      │
      ▼
GET /patients/John%20Doe/diseases
      │
      ▼
doctor_view.py (Flask route)
      │
      ▼
doctor_service.py
      │
      ▼
database.py connection
      │
      ▼
SQLite query (JOIN patients + diseases)
      │
      ▼
List of diseases returned
      │
      ▼
JSON response
      │
      ▼
Browser updates disease list
```

---

# Why This Architecture Is Good

The project uses **good software engineering practices**:

### Separation of Concerns

Each layer has a clear role:

| Layer    | Responsibility      |
| -------- | ------------------- |
| Web      | user interaction    |
| Service  | business logic      |
| Model    | database operations |
| Database | DB configuration    |
| Tests    | verification        |

---

### Easy Testing

Because logic is separated:

* models can be tested independently
* services can be tested independently
* database structure can be verified

---

### Maintainability

If something changes:

* new UI → change `doctor_view.py`
* new logic → change `doctor_service.py`
* new tables → change `database.py`

Other parts remain unaffected.

---

✅ **In short**

The project is structured like a **small real-world medical information system**:

```
CSV Data → Database → Service Logic → Web Interface → Doctor
```

---
