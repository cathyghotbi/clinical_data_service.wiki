

# `test_database.py`

This file contains **unit tests that verify the database structure and constraints**. It uses Python’s built-in **`unittest`** framework to automatically check whether the database behaves correctly.

The file begins by importing the `unittest` module, which provides tools for writing and running tests. It also imports the `os` module to work with files, and imports the `database` module from the `db` package so the tests can use the same database functions as the application.

A test class called `TestDatabase` is defined, and it inherits from `unittest.TestCase`. This allows the class to contain multiple test methods that will be automatically executed by the testing framework.

The `setUp` method runs **before each test case**. Inside this method, the variable `database.USE_TEST_DB` is set to `True`, which forces the program to use the **test database file instead of the production database**. This ensures that tests do not affect real data. The code then checks whether the test database file already exists, and if it does, it deletes the file so the tests start with a completely clean database. After that, the `create_tables()` function is called to recreate the necessary tables in the new test database.

The `tearDown` method runs **after each test case finishes**. In this method, the program resets `USE_TEST_DB` to `False`, returning the system to its normal configuration.

The first test method, `test_patients_table_exists`, verifies that the **patients table was created correctly**. The method opens a database connection and creates a cursor, then executes an SQL query on the internal SQLite table called `sqlite_master`, which stores information about all tables in the database. The query checks whether a table named `patients` exists. The test then asserts that the query returned a result. If the result is not `None`, it means the table exists. The connection is then closed.

The second test method, `test_diseases_table_exists`, works in the same way but checks for the existence of the **diseases table**. It queries `sqlite_master`, verifies that the table name appears in the database schema, and confirms that the result is not empty.

The third test method, `test_unique_constraint_on_diseases`, verifies that the **database prevents duplicate diseases for the same patient**. The test first inserts a test patient into the patients table. Then it inserts a disease called "Diabetes" for that patient. After that, it attempts to insert the same disease again using the `INSERT OR IGNORE` statement. Because the database schema has a UNIQUE constraint on `(patient_id, disease_name)`, the duplicate entry should be ignored. The test then counts the number of rows in the diseases table and checks that the count is exactly one. If the constraint works correctly, the test passes.

---

# `test_models.py`

This file contains **unit tests for the model layer**, specifically the functions responsible for inserting patients and diseases into the database.

The file starts by importing `unittest` and `os`, as well as the `database` module from the `db` package. It also imports the `patient` and `disease` modules from the `models` package so that the test cases can directly call their functions.

The test class `TestModels` inherits from `unittest.TestCase`, allowing it to define multiple test methods.

Just like in the previous test file, the `setUp` method prepares a **clean test environment before each test**. It enables the test database by setting `USE_TEST_DB` to `True`. If a previous test database file exists, it deletes it to ensure no leftover data remains. Then it calls `create_tables()` so the database schema is recreated.

The `tearDown` method runs after each test and resets the configuration by setting `USE_TEST_DB` back to `False`.

The first test method, `test_insert_patient_and_retrieve`, verifies that the `insert_patient` function correctly stores patient information. The test calls `insert_patient()` with a dictionary containing patient data such as ID, name, age, gender, and email. After inserting the patient, the test opens a database connection and queries the `patients` table to retrieve the name of the patient with ID 1. The test then checks whether the retrieved name matches "Test Patient". If it does, the insertion function worked correctly.

The second test method, `test_insert_disease_and_prevent_duplicates`, verifies that the disease insertion logic prevents duplicate diseases for the same patient. First, it inserts a test patient using the `insert_patient()` function. Then it calls `insert_disease()` twice with the same disease name ("Diabetes") for the same patient. Because the database schema and the SQL statement use a uniqueness constraint and `INSERT OR IGNORE`, only one record should actually be stored. The test queries the diseases table to count the number of entries and checks that the count equals one.

---

# `test_services.py`

This file contains **unit tests for the service layer**, specifically for the function that retrieves diseases for a patient by name.

The file imports the `unittest` and `os` modules, as well as the `database` module from the `db` package. It also imports the function `get_patient_diseases_by_name` from the service module so the test can directly verify its behavior.

A test class called `TestDoctorService` is defined and inherits from `unittest.TestCase`.

The `setUp` method prepares the testing environment before each test. As in the other test files, it enables the test database by setting `USE_TEST_DB` to `True`, removes any existing test database file, and recreates the tables using `create_tables()`.

After creating the tables, the method manually inserts test data into the database. It opens a connection, inserts a patient named "John Doe", and then inserts two diseases associated with that patient: "Diabetes" and "Asthma". The changes are committed and the connection is closed. This setup ensures that the database contains known data that the test can use.

The `tearDown` method runs after the test finishes and resets the database configuration by setting `USE_TEST_DB` back to `False`.

The test method `test_get_patient_diseases_by_name` checks whether the service function correctly retrieves diseases for a patient. The method calls `get_patient_diseases_by_name("John Doe")`, which should return a list of diseases associated with that patient. The test verifies three things: that the list contains exactly two items, that "Diabetes" is in the list, and that "Asthma" is also in the list. If all conditions are satisfied, the service function works correctly.

---

# `main.py`

This file serves as the **main entry point of the application**, responsible for initializing the database and loading data from a CSV file.

At the top, the file imports the `create_tables` function from the database module and the `load_patients_from_csv` function from the CSV loader service.

The code inside the `if __name__ == "__main__":` block runs only when the file is executed directly as a script. This prevents the code from running automatically if the module is imported elsewhere.

When the program starts, it first calls `create_tables()`. This ensures that the database and its tables exist before any data is inserted.

Next, the program calls `load_patients_from_csv("data/patients.csv")`. This function reads patient data from the specified CSV file and inserts the patients and their diseases into the database.

After the loading process finishes, the program prints a message indicating that the patients were successfully saved to the database.

---

✅ **Overall system including these files**

With these additional files, the project now includes:

* **Database layer** → creates and manages tables
* **Model layer** → inserts patients and diseases
* **Service layer** → retrieves patient disease information
* **CSV loader** → imports patient data from a file
* **Web interface (Flask)** → allows doctors to view diseases per patient
* **Test suite** → automatically verifies that the database, models, and services work correctly
* **Main script** → initializes the system and loads data

---


