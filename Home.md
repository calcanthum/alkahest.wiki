# Welcome to the Alkahest Wiki!

Alkahest is a Python library created to tackle a problem many developers face: maintaining consistency in database schema descriptions across different formats and locations. This problem often arises in larger projects, where database schemas might be represented in SQL for the database itself, SQLAlchemy models in the code, DBML for documentation, and so on. Keeping these representations in sync as the database evolves can be a tedious and error-prone task.

As of the latest update, Alkahest primarily focuses on parsing DBML schemas into custom Python classes that represent various components of a database. The parsing is handled by a series of functions defined in the `dbml_lark.py` script. These functions can parse DBML strings into `DataType`, `Column`, `Table`, and `Enum` Alkahest objects.

Future plans for Alkahest include extending the current parsing functions to support additional DBML features, as well as creating new functions to translate Alkahest classes into SQL and SQLAlchemy schemas. These improvements aim to make Alkahest a comprehensive tool for managing database schema translations.

Feel free to explore the [Architecture](Architecture) and [Class Descriptions](Class-Descriptions) pages to learn more about the design and structure of Alkahest.