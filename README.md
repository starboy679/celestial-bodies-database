# Celestial Bodies Database

A PostgreSQL database modeling the universe: galaxies, stars, planets, and moons, with primary/foreign keys and relationships between the tables.

Built as part of the freeCodeCamp **Relational Database** certification.

## Tech
- PostgreSQL
- SQL

## Usage
Restore the dump into a local PostgreSQL instance:

    psql -U postgres < universe.sql
    psql -U postgres universe

## Files
- `universe.sql` – full database dump (schema + data)
