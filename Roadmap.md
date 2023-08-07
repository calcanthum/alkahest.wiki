# Alkahest Project Roadmap

The Alkahest project aims to facilitate the automated documentation of database schemas, translating between DBML, SQL statements, and SQLAlchemy models using custom Python classes as an intermediary.

## Current State

As of the current version, Alkahest's core revolves around the `Translator` class, which facilitates translations between Alkahest objects and their representations in DBML and SQL. The project is actively working towards expanding these capabilities to include comprehensive translations to SQL and SQLAlchemy formats.

## Planned Features

1. **Enhanced SQL Support**: Building on the existing translation capabilities, introduce more comprehensive and intricate SQL translations.
2. **Extended SQLAlchemy Support**: Develop more detailed and accurate translations to SQLAlchemy models.
1. **Enhanced DBML Translation**: While Alkahest currently supports basic DBML translation, I plan to enhance this feature to support more complex DBML schemas.
3. **Full Translation Enhancement**: Work towards refining and perfecting the translation between all three formats - DBML, SQL statements, and SQLAlchemy models. This includes improving the existing DBML translation and introducing advanced functionalities for SQL and SQLAlchemy.
4. **Error Handling**: Improve and expand error handling and reporting