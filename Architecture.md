# Alkahest Architecture

## Introduction
Alkahest is a Python-based project designed as a universal translation layer between DBML, SQL, and SQLAlchemy. Its primary objective is to maintain consistency in database schema descriptions across these formats, ensuring synchronization and reducing manual effort.

## Core Component: The Translator Class
At the heart of Alkahest lies the `Translator` class, responsible for translating Alkahest objects into representations in DBML, SQL, and SQLAlchemy. This class serves as the central mechanism for schema translations, bridging the gap between different database schema representations.

## Database Component Classes
The Alkahest project is structured around several key classes, each representing a component of a database:
- `Database`: Represents the entire database.
- `Schema`: Represents a database schema.
- `Table`: Represents a table in a database.
- `Column`: Represents a column in a table.
- `DataType`: Represents the data type of a column.
- `ForeignKey`: Represents a foreign key in a column.
These classes encapsulate different components of a database, ensuring a structured approach to translating and representing database schemas.

The following diagram illustrates the relationships between these classes:

```
Database
├── Schema
│   └── Table
│       ├── Column
│       │   ├── DataType
│       │   └── ForeignKey
│       ├── Enum
│       └── View
└── Relationship

```

## Markdown Support
An integral feature of the Alkahest project is its Markdown documentation support. Each class has a `notes` attribute, which can be used to store human-readable documentation in Markdown format. This feature ensures that structural information about the database is always accompanied by relevant, easily accessible documentation.

## Further Details
For in-depth descriptions of each class, their attributes, and methods, refer to the [Class Descriptions](Class-Descriptions) page.