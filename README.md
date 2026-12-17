# 🌌 Celestial Bodies Database

A relational PostgreSQL database designed to represent and organize information about the universe, including galaxies, stars, planets, and moons.

This project was completed as part of the **freeCodeCamp Relational Database Certification**.

## 🛠️ Technologies

- PostgreSQL
- SQL

## 🗂️ Database Structure

The database contains five related tables:

| Table | Description |
|---|---|
| `galaxy` | Stores galaxy information |
| `star` | Stores stars and their properties |
| `planet` | Stores planets and their characteristics |
| `moon` | Stores moons and their planetary relationships |
| `planet_type` | Categorizes planets by type |

## ✨ Key Features

- Designed a relational database with five interconnected tables.
- Implemented primary keys and foreign key relationships.
- Used `SERIAL`-style sequences and default values for unique IDs.
- Applied `NOT NULL` and `UNIQUE` constraints.
- Modeled one-to-many relationships between galaxies, stars, planets, and moons.
- Inserted sample astronomical data.
- Exported the complete database structure and data into an SQL dump.

## 📁 Project Files

- `universe.sql` — Complete PostgreSQL database dump, including schema, relationships, constraints, sequences, and sample data.

## 🚀 Getting Started

### Prerequisites

- PostgreSQL 16 or compatible version.
- PostgreSQL command-line tools (`psql`).

### Restore the Database

Run the following command:

```bash
psql -U postgres -f universe.sql
```

The dump creates the `universe` database and expects the PostgreSQL role `freecodecamp` to exist.

### Connect to the Database

```bash
psql -U postgres -d universe
```

## 🎯 Skills Demonstrated

- Relational Database Design
- PostgreSQL
- SQL Data Definition Language (DDL)
- Primary and Foreign Keys
- Database Constraints
- Table Relationships
- Data Modeling

## 📜 Certification

Completed as part of the [freeCodeCamp Relational Database Certification](https://freecodecamp.org/certification/starboy249/relational-database-v8).

## 👨‍💻 Author

**Abdalbagi Mokhtar**

GitHub: [@starboy679](https://github.com/starboy679)
