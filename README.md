Periodic Table Database Project

This is my fourth project for the Relational Database Certification from freeCodeCamp.

I worked inside a Virtual Machine (VM) environment provided by GitHub, which was set up by freeCodeCamp. The environment included VS Code and PostgreSQL installed. All work was done through the terminal within VS Code.

In this project, I worked with an existing PostgreSQL database called periodic_table that contained information about chemical elements. My task was to fix and normalize the database, design proper relationships between tables, and build a Bash script to query the data.

I made several structural changes to the database. I renamed and adjusted columns such as atomic_mass, melting_point_celsius, and boiling_point_celsius, ensuring proper data types and constraints like NOT NULL. I also enforced UNIQUE and NOT NULL constraints on important fields like symbol and name in the elements table.

To improve the database design, I created a new types table to store element categories (metal, nonmetal, metalloid). I established relationships between tables by adding a foreign key column type_id in the properties table, linking it to the types table. I also set up a foreign key relationship between the properties and elements tables using atomic_number.

Additionally, I cleaned and normalized the data by capitalizing element symbols properly, removing unnecessary trailing zeros from atomic_mass values, and removing an invalid element with atomic_number 1000 from the database. I also inserted missing elements such as Fluorine and Neon into the database.

After fixing the database, I created a Bash script called element.sh. This script accepts a single argument representing an element's atomic number, symbol, or name. It queries the PostgreSQL database and returns detailed information about the element, including its atomic number, symbol, type, atomic mass, melting point, and boiling point.

The script handles different input cases and validates whether the element exists in the database. If no argument is provided, it prompts the user to supply one. If the element cannot be found, it outputs an appropriate message.

Through this project, I practiced:

- PostgreSQL database design and normalization
- Working with PRIMARY KEY, FOREIGN KEY, UNIQUE, and NOT NULL constraints
- Writing SQL queries with JOIN operations across multiple tables
- Modifying and cleaning existing datasets
- Bash scripting for interacting with a database using psql
- Handling user input and control flow in shell scripts

This project helped me strengthen my understanding of relational database design, data integrity, and building practical command-line tools that interact with a database.
