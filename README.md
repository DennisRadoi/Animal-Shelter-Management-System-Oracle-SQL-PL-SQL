# 🐾 Animal Shelter Management System — Oracle SQL & PL/SQL

![Oracle](https://img.shields.io/badge/Oracle-19c-F80000?style=for-the-badge&logo=oracle&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-Relational_Database-4479A1?style=for-the-badge)
![PL/SQL](https://img.shields.io/badge/PL%2FSQL-Database_Programming-F89820?style=for-the-badge)

## Overview

A relational database system designed to manage animal shelters and stray animal adoption processes using **Oracle Database 19c, SQL and PL/SQL**.

The project centralizes information about animals, shelters, adopters, employees, veterinary treatments, adoption requests, events and reviews. It implements database-level business logic, reporting, data integrity rules and automated adoption workflows.

Developed as an academic project at the Faculty of Mathematics and Computer Science, University of Bucharest, during the 2025–2026 academic year.

## Key Features

- **Shelter management:** locations, capacity, contact information and employees.
- **Animal management:** species, breeds, weight, birth date and shelter admission date.
- **Adoption management:** request registration, approval, rejection and availability tracking.
- **Veterinary care:** treatment history, dosage, species-specific recommendations and veterinarian assignments.
- **Employee management:** specialized administrator and veterinarian roles, salary validation and payroll limits.
- **Event management:** adoption fairs, volunteering events, employee assignments and adopter participation.
- **Reviews:** shelter ratings submitted by adopters.
- **Reporting:** shelter statistics, veterinary activity and animal maintenance cost calculations.

## Database Design

The relational schema contains **19 tables and 13 sequences**, with primary keys, foreign keys, composite keys, unique constraints and check constraints. The project documentation includes an entity-relationship diagram and a conceptual diagram (pages 6–7).

| Domain | Tables |
| --- | --- |
| Geographic information | `JUDET`, `LOCALITATE`, `ADRESA` |
| Shelters | `ADAPOST` |
| Animals | `ANIMAL`, `SPECIE`, `RASA` |
| Employees and specialized roles | `ANGAJAT`, `ADMINISTRATOR`, `VETERINAR` |
| Adoption | `ADOPTATOR`, `CERERE_ADOPTIE` |
| Veterinary care | `TRATAMENT`, `ESTE_PENTRU`, `PRIMESTE` |
| Events | `EVENIMENT`, `GESTIONEAZA`, `PARTICIPA` |
| Reviews | `RECENZIE` |

### Main Relationships

```mermaid
erDiagram
    JUDET ||--o{ LOCALITATE : contains
    LOCALITATE ||--o{ ADRESA : contains
    ADRESA ||--o| ADAPOST : locates
    ADAPOST o|--o{ ANIMAL : houses
    ADAPOST ||--o{ ANGAJAT : employs
    ANGAJAT ||--o| ADMINISTRATOR : specializes
    ANGAJAT ||--o| VETERINAR : specializes
    SPECIE o|--o{ RASA : includes
    RASA ||--o{ ANIMAL : classifies
    ANIMAL ||--o{ PRIMESTE : receives
    VETERINAR ||--o{ PRIMESTE : administers
    TRATAMENT ||--o{ PRIMESTE : records
    SPECIE ||--o{ ESTE_PENTRU : relates
    TRATAMENT ||--o{ ESTE_PENTRU : relates
    ADOPTATOR o|--o{ CERERE_ADOPTIE : submits
    ANIMAL o|--o{ CERERE_ADOPTIE : concerns
    ADMINISTRATOR o|--o{ CERERE_ADOPTIE : evaluates
    ADAPOST ||--o{ EVENIMENT : organizes
    EVENIMENT ||--o{ GESTIONEAZA : managed_by
    ANGAJAT ||--o{ GESTIONEAZA : manages
    EVENIMENT ||--o{ PARTICIPA : includes
    ADOPTATOR ||--o{ PARTICIPA : attends
    ADAPOST o|--o{ RECENZIE : receives
    ADOPTATOR o|--o{ RECENZIE : writes
```

The diagram summarizes the logical relationships; refer to the original documentation for the complete schema and constraints.

## PL/SQL Implementation

### Stored Procedures and Functions

| Object | Type | Description |
| --- | --- | --- |
| `Raport` | Procedure | Generates shelter statistics, ranks the top three shelters by dog population and identifies employees involved in events. |
| `Raport_Veterinari` | Procedure | Generates detailed veterinary activity reports, including treated animals and treatment history. |
| `Cost_Animal` | Function | Calculates treatment and food expenses over a period of up to six months, including additional costs for animals weighing at least 20 kg. |
| `ex9` | Procedure | Retrieves animals of a specified breed that received a specified treatment, with custom exception handling for invalid inputs, incompatible treatments and missing history. |

### Database Triggers

| Trigger | Type | Purpose |
| --- | --- | --- |
| `trg_salariu` | Statement-level DML | Rejects employee inserts or updates that cause a shelter's total payroll to exceed 65,000 RON. |
| `trg_functie` | Row-level DML | Validates employee age, role-specific minimum salaries and salary changes. |
| `trigger_gardian` | Schema-level DDL | Restricts CREATE, ALTER and DROP operations outside designated working hours, with an exception for temporary test tables matching `TMP%`. |

### Adoption Management Package

The `pachet_ex13` package encapsulates the adoption workflow through reusable procedures, functions and custom collection types.

| Package member | Purpose |
| --- | --- |
| `zile_sedere` | Calculates the duration of an animal's shelter stay. |
| `status_cerere` | Returns the current status of an adoption request. |
| `afiseaza_animale_disponibile` | Displays available animals in a shelter. |
| `inregistreaza_cerere` | Registers an adoption request. |
| `solutioneaza_cerere` | Processes an adoption request through approval or rejection. |

The intended approval workflow removes the adopted animal from its shelter and automatically rejects other pending requests for the same animal.

## Technical Concepts

- Entity-relationship and conceptual database modeling
- Relational schema implementation and referential integrity
- SQL DDL and DML statements
- Sequences and composite primary keys
- Multi-table joins, subqueries, aggregation and date functions
- Explicit and parameterized cursors
- PL/SQL records, associative arrays, nested tables and VARRAYs
- `BULK COLLECT` and custom exception handling
- Statement-level, row-level and schema-level triggers
- PL/SQL package specifications and bodies
- Database-level business rule validation

## Getting Started

### Prerequisites

- Oracle Database 19c (original development environment)
- Oracle SQL Developer or another compatible Oracle SQL client
- Git

### Setup

1. Clone the repository:

   ```bash
   git clone https://github.com/DennisRadoi/Animal-Shelter-Management-System-Oracle-SQL-PL.git
   cd Animal-Shelter-Management-System-Oracle-SQL-PL
   ```

2. Connect to an Oracle database using a dedicated development schema.
3. Create the sequences and tables in dependency order, then insert the sample data.
4. Create the collection types, procedures, functions and package described in the project documentation.
5. Create the DML triggers and install the schema-level DDL trigger last, to avoid restricting setup operations.
6. Enable output in SQL Developer and execute the test examples:

   ```sql
   SET SERVEROUTPUT ON;
   ```

   ```sql
   BEGIN
       Raport;
       Raport_Veterinari;
   END;
   /
   ```

> The DDL trigger uses the database session's date and time settings, including territory-dependent weekday numbering. Review its behavior before enabling it in a development schema.

## Documentation

The project is accompanied by a 100-page technical report covering requirements, ER and conceptual diagrams, schema creation, sample data, PL/SQL implementation and execution examples in Oracle SQL Developer.


