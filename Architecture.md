# Alkahest Architecture

Alkahest is built on a class-based architecture, representing the various components of a database. The architecture is composed of six key classes: `Database`, `Schema`, `Table`, `Column`, `DataType`, and `ForeignKey`. Each class encapsulates a component of a database (or an entire database) and is capable of representing itself in three different languages: DBML, SQLAlchemy, and SQL.

## Database Class

At the top of the hierarchy is the `Database` class. An instance of this class represents a whole database. It has two main attributes:

- `name`: The name of the database.
- `schemas`: A dictionary of `Schema` objects that represent the schemas in the database.

## Schema Class

The `Schema` class represents a schema within the database. A schema is a way to logically group tables in a database. Each `Schema` object has two main attributes:

- `name`: The name of the schema.
- `tables`: A dictionary of `Table` objects that represent the tables in the schema.

## Table Class

The `Table` class represents a table within a schema. Each `Table` object has two main attributes:

- `name`: The name of the table.
- `columns`: A dictionary of `Column` objects that represent the columns in the table.

## Column Class

The `Column` class represents a column within a table. Each `Column` object has several attributes:

- `name`: The name of the column.
- `data_type`: A `DataType` object that represents the data type of the column.
- `nullable`: A boolean that indicates whether the column is nullable.
- `default_value`: The default value of the column.
- `primary_key`: A boolean that indicates whether the column is a primary key.
- `foreign_keys`: A list of `ForeignKey` objects that represent the foreign keys of the column.

## DataType Class

The `DataType` class represents a data type of a column. Each `DataType` object has three attributes:

- `dbml`: The name of the data type in DBML.
- `sqlalchemy`: The name of the data type in SQLAlchemy.
- `sql`: The name of the data type in SQL.

## ForeignKey Class

The `ForeignKey` class represents a foreign key in a column. Each `ForeignKey` object has three attributes:

- `name`: The name of the foreign key.
- `table`: The name of the table the foreign key references.
- `column`: The name of the column the foreign key references.

The following diagram illustrates the relationships between these classes:

```
Alkahest
└── Schema
    └── Table
        └── Column
            ├── DataType
            └── ForeignKey
```

Each class in Alkahest is designed to understand its own structure in DBML, SQLAlchemy, and SQL. This allows Alkahest to translate between these three languages seamlessly and maintain the consistency of database schema descriptions.

For more information about each class, visit our [Class Descriptions](link-to-class-descriptions) page.

## Relationship Class

The `Relationship` class represents a relationship between two tables in a database. Each `Relationship` object has five attributes:

- `table1`: The name of the first table in the relationship.
- `table2`: The name of the second table in the relationship.
- `column1`: The column in the first table involved in the relationship.
- `column2`: The column in the second table involved in the relationship.
- `foreign_keys`: The foreign keys defining the relationship.

## View Class

The `View` class represents a view in a database. Each `View` object has three attributes:

- `name`: The name of the view.
- `columns`: The columns in the view.
- `query`: The SQL query that defines the view.

## Translator Class

The `Translator` class is defined in the "alkahest_functions.py" file. This class provides methods to translate Alkahest objects into their respective representations in DBML, SQL, and SQLAlchemy. Each `Translator` object has one attribute:

- `obj`: The Alkahest object to be translated.

This class has the following methods:

- `to_dbml()`: Translates the Alkahest object into its DBML representation.
- `to_sqlalchemy()`: Translates the Alkahest object into its SQLAlchemy representation.
- `to_sql()`: Translates the Alkahest object into its SQL representation.

The following diagram illustrates the relationships between these classes:

```
Alkahest
└── Database
    └── Schema
        └── Table
            └── Column
                ├── DataType
                └── ForeignKey
            └── Relationship
        └── View
└── Translator
```

Each class in Alkahest is designed to understand its own structure in DBML, SQLAlchemy, and SQL. This allows Alkahest to translate between these three languages seamlessly and maintain the consistency of database schema descriptions.

For more information about each class, visit our [Class Descriptions](Class-Descriptions) page.
