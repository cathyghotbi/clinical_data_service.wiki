Explanations of  **each file in plain English**, describing **what all the lines do together**, but in **paragraph form instead of line-by-line bullets**.

---

# 1. `database.py`

This file is responsible for **creating and connecting to the SQLite database** used by the program.

The code starts by importing the built-in Python modules **`sqlite3`** and **`os`**. The `sqlite3` module allows Python to work with an **SQLite database**, while `os` is used for working with file paths.

Next, the variable `BASE_DIR` stores the **absolute directory path of the current Python file**. This ensures that the program can correctly locate database files regardless of where the program is run from.

Two database file paths are then defined. `PROD_DB_PATH` points to the file **patients.db**, which is intended for the **production (real) database**. `TEST_DB_PATH` points to **test_patients.db**, which can be used for testing purposes. Both paths are created relative to the project folder.

The variable `USE_TEST_DB` acts as a **switch** that determines which database will be used. If it is `False`, the program uses the production database (`patients.db`). If it is set to `True`, the program will instead use the test database.

The function `get_connection()` is responsible for **opening a connection to the database**. It checks the value of `USE_TEST_DB`, selects the appropriate database file path, and then calls `sqlite3.connect()` to create and return a connection object.

The function `create_tables()` is used to **create the database tables if they do not already exist**. It first opens a database connection using `get_connection()`, and then creates a cursor object, which allows SQL commands to be executed.

The first SQL command creates a table called **patients** if it does not already exist. This table stores patient information such as:

* `id` (primary key)
* `name`
* `age`
* `gender`
* `email`

The second SQL command creates a table called **diseases**. This table stores diseases associated with patients. Each record contains:

* an automatically generated `id`
* a `patient_id` that links to the patients table
* the `disease_name`

The table also defines a **UNIQUE constraint** on `(patient_id, disease_name)` so the same disease cannot be stored twice for the same patient. Additionally, a **foreign key constraint** ensures that each `patient_id` must exist in the `patients` table.

After the tables are created, the changes are saved using `commit()`, and the database connection is closed.

---

# 2. `disease.py`

This file contains logic for **adding diseases to the database**.

It begins by importing the `get_connection` function from the database module so that it can connect to the database.

The function `insert_disease(patient_id, disease_name)` is used to **add a disease for a specific patient**. The function starts by opening a database connection and creating a cursor.

It then executes an SQL command that inserts a new record into the **diseases table**, providing the patient ID and the disease name as values.

The statement uses **`INSERT OR IGNORE`**, which means that if the combination `(patient_id, disease_name)` already exists (because of the UNIQUE constraint), the database will simply ignore the insertion instead of throwing an error.

Finally, the transaction is committed so the change is saved, and the database connection is closed.

---

# 3. `patient.py`

This file contains logic for **inserting or updating patient information in the database**.

It imports the `get_connection` function so that it can connect to the database.

The function `insert_patient(patient)` receives a **dictionary containing patient data** such as ID, name, age, gender, and email.

The function opens a database connection and creates a cursor. It then executes an SQL statement that inserts a new patient into the **patients table**.

The SQL command uses **`INSERT OR REPLACE`**, which means that if a patient with the same `id` already exists, the existing row will be replaced with the new data. This allows the function to act as both **an insert and an update operation**.

The values inserted into the database come from the dictionary fields of the `patient` object.

Once the SQL command is executed, the changes are committed and the database connection is closed.

---

# 4. `csvloader.py`

This file is responsible for **reading patient data from a CSV file and inserting it into the database**.

It begins by importing the `csv` module for reading CSV files. It also imports the functions `insert_patient` and `insert_disease` so that it can store data in the database.

The function `load_patients_from_csv(csv_file_path)` takes the **path to a CSV file** as input. It opens the file using UTF-8 encoding and creates a `DictReader`. A `DictReader` reads each row of the CSV file as a dictionary where the keys correspond to the column names.

The function then loops through every row in the CSV file. For each row, it reads the `id` field and converts it into an integer.

Next, it constructs a dictionary containing the patient's information (ID, name, age, gender, and email) and passes this dictionary to the `insert_patient()` function so the patient is stored in the database.

After inserting the patient, the code looks for a column called **`diseases`** in the CSV row. If the column exists and contains data, it processes the list of diseases.

The diseases are assumed to be stored as a **comma-separated string**. The code splits the string into individual disease names, removes extra whitespace using `strip()`, and ignores any empty values.

For each disease found, the function calls `insert_disease()` with the patient ID and the disease name so that each disease is stored in the diseases table.

---

# 5. `doctor_service.py`

This file contains **business logic used by the doctor interface** to retrieve data from the database.

It imports `get_connection` so it can query the database.

The function `get_patient_diseases_by_name(patient_name)` retrieves all diseases associated with a patient whose name is provided.

The function opens a database connection and creates a cursor. It then runs an SQL query that joins the **patients table** with the **diseases table** using the patient ID.

The query selects the patient name and disease name for records where the patient name matches the provided parameter. The results are ordered alphabetically by disease name.

The query results are retrieved using `fetchall()`, which returns a list of rows from the database. The connection is then closed.

If no rows were found, the function returns an empty list. Otherwise, it extracts the disease names from each row and returns them as a simple Python list.

---

# 6. `doctor_view.py`

This file implements a **web interface for doctors using Flask**.

It begins by importing components from the Flask framework: `Flask`, `jsonify`, `render_template_string`, and `request`. It also imports `get_connection` to query the database and the service function `get_patient_diseases_by_name`.

A Flask application object named `doctor_view_web_select` is created.

The first route defined is the root route `/`, which returns a simple HTML page. The HTML page contains a dropdown menu for selecting a patient and a list that will display diseases.

Inside the HTML page there is JavaScript code that runs in the browser. When the page loads, it sends a request to the `/patients` endpoint using `fetch()`. The server responds with a JSON list of patient names. The JavaScript code then dynamically adds those names as options inside the dropdown menu.

Another JavaScript event listener watches for changes in the dropdown menu. When the user selects a patient, the browser sends a request to `/patients/<patient_name>/diseases`. The patient name is encoded to make it safe for use in a URL.

If the server returns a 404 response, the code treats it as meaning no diseases were found. Otherwise, it receives a JSON response containing a list of diseases.

The JavaScript then updates the HTML list to show the diseases. If the list is empty, it displays a message saying that no diseases were found.

The next Flask route `/patients` returns a JSON list of all patient names stored in the database. It opens a database connection, runs a query to select the `name` column from the patients table, collects the names into a Python list, and returns them as JSON.

Another route `/patients/<patient_name>/diseases` returns the diseases for a specific patient. It calls the service function `get_patient_diseases_by_name()`. If the patient has no diseases, it returns a JSON response with an empty list and a **404 status code**. Otherwise, it returns the patient name and the list of diseases as JSON.

Finally, the file contains a main block that runs the Flask application when the script is executed directly. The server is started in **debug mode**, which allows automatic reloading and better error messages during development.

---

✅ **In summary:**

The whole system works like this:

1. `database.py` → manages the database and tables
2. `patient.py` → inserts patient data
3. `disease.py` → inserts diseases linked to patients
4. `csvloader.py` → loads patients and diseases from a CSV file
5. `doctor_service.py` → retrieves diseases for a specific patient
6. `doctor_view.py` → provides a **web interface where a doctor can select a patient and see their diseases**

---
