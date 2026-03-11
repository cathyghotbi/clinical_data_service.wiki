
# 1️⃣ Why does `doctor_service.py` return only `row[1]`?

### The tricky part

In the SQL query:

```sql
SELECT p.name, d.disease_name
FROM patients p
JOIN diseases d ON p.id = d.patient_id
WHERE p.name = ?
ORDER BY d.disease_name
```

Each row returned from the database contains **two columns**:

```
row[0] → patient name
row[1] → disease name
```

But the function returns:

```python
[row[1] for row in rows]
```

The query returns both the **patient name** and the **disease name**, but the service function only needs the diseases. Since `row[0]` always contains the same patient name for every result, it is unnecessary to return it. Therefore the function extracts only `row[1]`, which contains the disease names, and returns them as a list.

Example returned result:

```python
["Asthma", "Diabetes"]
```

---

# 2️⃣ Why does the `patients` table use `id INTEGER PRIMARY KEY` instead of `AUTOINCREMENT`?

### The tricky part

Developers often assume **AUTOINCREMENT is always required**, but it is not.

The `patients` table uses `id INTEGER PRIMARY KEY` because SQLite automatically treats this column as the **row identifier** and automatically generates unique values if needed.

However, in this project the patient IDs come from the **CSV file**, so they are inserted manually. Because of this, `AUTOINCREMENT` is not necessary.

The `diseases` table uses `AUTOINCREMENT` because disease records are created automatically and do not come with predefined IDs.

---

# 3️⃣ Why does `doctor_view.py` return `404` when no diseases are found?

### The tricky part

Some people assume an empty list should always return `200`.

The route returns:

```python
return jsonify({"patient": patient_name, "diseases": []}), 404
```

The route returns a **404 status code** to indicate that **no disease records exist for the requested patient**.

This helps the frontend distinguish between two situations:

1. The request succeeded and diseases exist
2. No records were found

The JavaScript code checks for this case and handles it gracefully by displaying:

```
No diseases found.
```

This approach makes the API behavior clearer for the client.

---

# ⭐ One more tricky concept

### “Why does the CSV loader insert the patient first and diseases second?”

Diseases reference patients through the **foreign key `patient_id`**. Because of this relationship, the patient must already exist in the `patients` table before diseases referencing that patient can be inserted.

If the disease were inserted first, the database would reject the insertion because the foreign key would reference a **non-existent patient**.

So the correct order is:

```
1. Insert patient
2. Insert diseases linked to that patient
```

---

# 🎯 A very good closing explanation:

> The application loads patient data from CSV into an SQLite database, stores patients and diseases in separate tables with relational constraints, exposes disease data through a service layer and Flask web interface, and verifies functionality using automated unit tests with a dedicated test database.

---


