# Alkahest Class Descriptions

This page provides a detailed description of each class in the Alkahest project, including the central `Translator` class and various database component classes such as `DataType`, `Column`, `Table`, `ForeignKey`, and others.

## Translator Class

The `Translator` class provides methods to translate Alkahest objects into their respective representations in DBML, SQL, and SQLAlchemy. Each `Translator` object has one attribute:

- `obj`: The Alkahest object to be translated.

This class has the following methods:

- `to_dbml()`: Translates the Alkahest object into its DBML representation.
- `to_sqlalchemy()`: Translates the Alkahest object into its SQLAlchemy representation.
- `to_sql()`: Translates the Alkahest object into its SQL representation.

## Database Class

An instance of the `Database` class represents a whole database. It has two main attributes:

- `name`: The name of the database.
- `schemas`: A dictionary of `Schema` objects that represent the schemas in the database.
- `notes`: An optional string representing the Markdown documentation for this database.

**Example:**

```python
database = Database('AlembIQ', [schema])
print(database.name)  # Outputs: 'AlembIQ'
print(database.schemas[0].name)  # Outputs: 'LabManagement'
```

## Schema Class

The `Schema` class represents a schema within the database. A schema is a way to logically group tables in a database. Each `Schema` object has two main attributes:

- `name`: The name of the schema.
- `tables`: A dictionary of `Table` objects that represent the tables in the schema.
- `notes`: An optional string representing the Markdown documentation for this schema.

**Example:**

```python
schema = Schema('LabManagement', [table])
print(schema.name)  # Outputs: 'LabManagement'
print(schema.tables[0].name)  # Outputs: 'Lab'
```

## Table Class

The `Table` class represents a table within a schema. Each `Table` object has two main attributes:

- `name`: The name of the table.
- `columns`: A dictionary of `Column` objects that represent the columns in the table.
- `notes`: An optional string representing the Markdown documentation for this table.

```python
table = Table('Lab', [id_column, name_column])
print(table.name)  # Outputs: 'Lab'
print(table.columns[0].name)  # Outputs: 'id'
print(table.columns[1].name)  # Outputs: 'name'
```

## Column Class

The `Column` class represents a column within a table. Each `Column` object has several attributes:

- `name`: The name of the column.
- `data_type`: A `DataType` object that represents the data type of the column.
- `nullable`: A boolean that indicates whether the column is nullable.
- `default_value`: The default value of the column.
- `primary_key`: A boolean that indicates whether the column is a primary key.
- `foreign_keys`: A list of `ForeignKey` objects that represent the foreign keys of the column.
- `notes`: An optional string representing the Markdown documentation for this column.

**Example:**

```python
id_column = Column('id', integer)
print(id_column.name)  # Outputs: 'id'
print(id_column.type.name)  # Outputs: 'integer'
```

## DataType Class

The `DataType` class represents a data type of a column. Each `DataType` object has three attributes:

- `dbml`: The name of the data type in DBML.
- `sqlalchemy`: The name of the data type in SQLAlchemy.
- `sql`: The name of the data type in SQL.

**Example:**

```python
integer = DataType('integer')
print(integer.name)  # Outputs: 'integer'
```

## ForeignKey Class

The `ForeignKey` class represents a foreign key in a column. Each `ForeignKey` object has three attributes:

- `name`: The name of the foreign key.
- `table`: The name of the table the foreign key references.
- `column`: The name of the column the foreign key references.
- `notes`: An optional string representing the Markdown documentation for this foreign key.

## Relationship Class

The `Relationship` class represents a relationship between two tables in a database. Each `Relationship` object has five attributes:

- `table1`: The name of the first table in the relationship.
- `table2`: The name of the second table in the relationship.
- `column1`: The column in the first table involved in the relationship.
- `column2`: The column in the second table involved in the relationship.
- `foreign_keys`: The foreign keys defining the relationship.
- `notes`: An optional string representing the Markdown documentation for this relationship.

## View Class

The `View` class represents a view in a database. Each `View` object has three attributes:

- `name`: The name of the view.
- `columns`: The columns in the view.
- `query`: The SQL query that defines the view.
- `notes`: An optional string representing the Markdown documentation for this view.

## Enum Class

An instance of the `Enum` class represents an enumeration in a database. It has two main attributes:

- `name`: The name of the enumeration.
- `values`: The values of the enumeration.

This class is used when you want to represent a column that can only take one of a small set of possible values, such as days of the week, seasons, etc.
