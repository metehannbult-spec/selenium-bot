# Connecting Python to MySQL

In this article I explain how to connect a Python application to a **MySQL** database using `mysql-connector-python`, and how I used it in a small school database project.

## 1. Installation

```bash
pip install mysql-connector-python
```

You also need a running MySQL server (for example via XAMPP, WampServer or MySQL Community Server).

## 2. Opening a connection

```python
import mysql.connector

mydb = mysql.connector.connect(
    host="localhost",
    user="yourusername",
    password="yourpassword",
    database="yourdatabase"
)
print(mydb)
```

If the connection succeeds, the connection object is printed to the console.

## 3. Running a query – listing databases

```python
mycursor = mydb.cursor()
mycursor.execute("SHOW DATABASES")

for db in mycursor:
    print(db)
```

A **cursor** sends SQL commands to the server and lets you iterate over the results.

## 4. Organizing the code – the `DBManager` class

In `dbmanager.py` I wrapped the database logic in a class for a school database (`schooldb`):

| Method | Purpose |
|---|---|
| `__init__()` | Opens the connection and creates a cursor, with error handling |
| `ogrenci_listesi()` | Lists all students (`SELECT * FROM student`) |
| `ogrenci_ekle(ad, soyad)` | Adds a student with a **parameterized** `INSERT` query |
| `baglantiyi_kapat()` | Closes the cursor and the connection |

## Best practices

- Use **parameterized queries** (`%s` placeholders) instead of string concatenation to prevent SQL injection.
- Call `commit()` after `INSERT`, `UPDATE` or `DELETE` so changes are saved.
- Wrap database calls in `try / except mysql.connector.Error`.
- Never commit real passwords to GitHub — use environment variables instead.
