# Python & MySQL – Database Connection Tutorial

A simple, beginner-friendly Python script that connects to a local MySQL server and lists all available databases.

## 🛠️ Prerequisites

Make sure the following are installed on your machine:

1. **Python 3.x**
2. **MySQL Server** (via XAMPP, WampServer or MySQL Community Server)
3. **MySQL Connector for Python**:

```bash
pip install mysql-connector-python
```

## ▶️ The script

```python
import mysql.connector

connection = mysql.connector.connect(
    host="localhost",
    user="root",
    password="your_password",
    database="schooldb"
)

mycursor = connection.cursor()
mycursor.execute("SHOW DATABASES")

for db in mycursor:
    print(db)
```

## 🚀 Run

1. Start your MySQL server.
2. Replace `your_password` with your own MySQL password.
3. Run the script:

```bash
python demo-schooldb.py
```

You should see every database on the server printed in the console.

## ❓ Troubleshooting

| Error | Possible cause |
|---|---|
| `Access denied for user` | Wrong username or password |
| `Unknown database` | The database name does not exist yet — create it first |
| `Can't connect to MySQL server` | The MySQL server is not running |
