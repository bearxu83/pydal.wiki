Hope to add index ability into pydal.

the syntax could be:
 db.define_table('cats',
  Field('name', is_index=True),  
  Field('identity_id', is_index=Index(with=['name'], unique=True))

Support SQLite first.

In migration:
1) drop index
2) drop the column and drop the index

Index Part:
Create Index
Create Unique Index

db_name, index_name, table_name

field_names

