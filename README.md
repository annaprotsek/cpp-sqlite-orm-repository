# CI/CD Records with SQLite ORM (C++20, Repository pattern)

A console application that stores CI/CD data — **projects** and their **builds** — in SQLite using [sqlite_orm](https://github.com/fnc12/sqlite_orm). It demonstrates the Repository pattern, a DAO for the dependent entity, transactions, and a side-by-side comparison of the raw SQLite C API vs. an ORM.

> Study project (university course). Continued in [cpp-ci-build-tracker](https://github.com/annaprotsek/cpp-ci-build-tracker).

## Data model

- `projects` (id PK, name UNIQUE, language, repository_url, owner)
- `builds` (id PK, project_id FK → projects.id, build_number, branch, status, duration_sec CHECK ≥ 0, started_at, UNIQUE(project_id, build_number))
- One-to-many: a project has many builds.

## What it shows

- Schema mapping and `sync_schema()` with seed data
- Repository interface + sqlite_orm implementation
- Queries: filtering, sorting, aggregates, JOIN
- Transactions
- Raw SQLite C API vs. sqlite_orm comparison (`RawSqliteDemo.cpp`)

## Tech stack

C++20 · SQLite · sqlite_orm · CMake · vcpkg (manifest mode)

## Build (Windows)

Requires CMake ≥ 3.21, Ninja and vcpkg (default path `C:\vcpkg`).

```powershell
cmake --preset default
cmake --build build
.\build\BuildORM.exe
```

The database file `build_orm.db` is recreated on every run.
