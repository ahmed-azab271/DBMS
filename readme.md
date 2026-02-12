# Simple Bash DBMS

**Short description**

A lightweight file-based mini-database management system implemented in **Bash**. It provides an interactive text menu to create and manage "databases" (directories) and "tables" (plain text files), and supports basic operations: create/drop/list databases, create/list/drop tables, insert/select/delete/update rows.

---

## Features

- Create and drop databases (each database is a directory).
- Create and drop tables inside a database (tables are plain text files).
- Insert rows into tables, with simple column typing and validation.
- Select (read) rows and display table metadata.
- Update and delete rows by selection.
- Interactive, menu-driven user interface that runs in the terminal.

---

## Requirements

- Unix-like environment (Linux, macOS) or Windows with WSL / Git Bash.
- `bash` (POSIX compatible shell). The script uses common utilities like `awk`, `sed`, `cut`.

---

## Installation / Setup

1. Make the main script executable (the project script file is named `Database_Management_System`):

   ```bash
   chmod +x Database_Management_System
   ```

2. Run the script:

   ```bash
   ./Database_Management_System
   ```

---

## High-level usage

When you run the script you will see a top-level menu with options such as:

- **Create Database** — create a new folder with the specified name.
- **List Databases** — show existing database directories.
- **Connect to Database** — switch into a database to manage its tables.
- **Drop Database** — delete an existing database directory (with confirmation).
- **Exit** — quit the program.

After connecting to a database, a sub-menu allows table operations:

- **Create Table** — interactively define column names and types, and create a table file. The script keeps table metadata (column definitions) and table rows in a text file.
- **List Tables** — show table files inside the connected database.
- **Drop Table** — delete a table file.
- **Insert Into Table** — add a new row; input is validated against column types/count.
- **Select From Table** — display rows and metadata.
- **Delete From Table** — delete a selected row.
- **Update Table** — update selected row fields.

> The script uses plain text files and common separators (commas) to store metadata and rows. The first line of a table stores metadata (columnName:Type pairs separated by commas), and subsequent lines are rows of comma-separated field values.

---

## Example session

```
[Main Menu]
0) Create Database
1) List Databases
2) Connect to Database
3) Drop Database
4) Exit
Choose an option: 0
Enter The Name Of Database : mydb
The Database Created Successfully

# connect
Choose option 2 (Connect to Database), enter `mydb`.
# in DB submenu: create a table with columns id:int,name:str
# insert a row, then select to see it
```

