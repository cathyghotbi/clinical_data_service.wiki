
 **Architecture and design decisions**

# 1️⃣ Why is the project split into layers (database, models, services, views)?

Understanding of **separation of concerns**

The project is split into layers so that **each layer has a single responsibility**.
This makes the code easier to maintain, test, and extend.

* The **database layer** handles connections and table creation.
* The **model layer** performs database operations like inserting patients and diseases.
* The **service layer** contains business logic such as retrieving diseases for a patient.
* The **view layer** handles user interaction through the web interface.

Because these responsibilities are separated, changes in one layer usually **do not affect the others**.

Example: If the UI changes, the database logic does not need to change.

---

# 2️⃣ Why does the project use a test database?

Understanding of **safe testing practices**.

The project uses a separate **test database (`test_patients.db`)** so that automated tests do not affect the real data stored in the production database.

During testing:

* `USE_TEST_DB` is set to `True`
* The test database is recreated before each test
* Test data is inserted
* The results are verified

This ensures that tests are **repeatable, isolated, and safe**.

If the tests used the real database, they could accidentally **modify or delete real data**.

---

# 3️⃣ Why is there a UNIQUE constraint on `(patient_id, disease_name)`?

Understanding of **data integrity**.

The UNIQUE constraint ensures that the **same disease cannot be stored multiple times for the same patient**.

For example, without the constraint, the database might contain:

```
Patient 1 → Diabetes
Patient 1 → Diabetes
Patient 1 → Diabetes
```

This would create duplicate data and incorrect results.

The constraint ensures that the combination of **patient ID and disease name must be unique**, which maintains **data consistency**.

---

# 4️⃣ Why does the project use a service layer instead of querying the database directly in the Flask routes?

Understanding of **architecture and maintainability**.

The service layer separates **business logic from the web interface**.

Instead of writing database queries inside the Flask routes, the routes call service functions that contain the logic.

This has several benefits:

* The logic can be **reused by other parts of the application**
* The code becomes **easier to test**
* The web layer remains **simpler and cleaner**

For example:

```
doctor_view.py  → handles HTTP requests
doctor_service.py → retrieves diseases from the database
```

This separation makes the system easier to maintain and extend.

---

# 5️⃣ What does `INSERT OR IGNORE` do in the database queries?

Understanding of **SQL conflict handling**.

`INSERT OR IGNORE` attempts to insert a new record into the database. If the insertion violates a constraint (such as a UNIQUE constraint), the database **ignores the operation instead of raising an error**.

In this project, it is used when inserting diseases:

```
INSERT OR IGNORE INTO diseases (patient_id, disease_name)
```

If the same disease already exists for the patient, the database simply skips the insertion.

This prevents duplicates while keeping the program from crashing.

---

# 6️⃣ Why does the `setUp()` method delete the test database file?

The test database file is deleted so that each test starts with a **completely clean database**.

If previous data remained in the database, tests could produce **incorrect results** because old records might affect the queries.

By deleting the database file and recreating the tables before each test, the tests become:

* **independent**
* **repeatable**
* **reliable**

---

> The system is a layered Python application that imports patient data from CSV into an SQLite database, provides service logic for retrieving patient diseases, exposes the data through a Flask web interface, and includes automated unit tests using a separate test database to ensure correctness.

---


