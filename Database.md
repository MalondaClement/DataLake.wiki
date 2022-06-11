# Databse Module

```python
database.connect_to_database() -> mysql.connector.connection.MySQLConnection
```
Connection to MySQL database "datalake" using localhost
Asks for a username and a password
* Returns:
    * `cnx` (`mysql.connector.connection.MySQLConnection`): connection object

---

```python
database.init_database(cursor: mysql.connector.cursor.MySQLCursor)
```
Function used to initialize all the tables in the database
* Parameters:
    * `cursor` (`mysql.connector.cursor.MySQLCursor`): SQL cursor used to send queries to the DB
*Returns:
    * `None`

---

```python
database.clear_database(cursor: mysql.connector.cursor.MySQLCursor)
```
Function used to clear the DB
* Parameters:
    * `cursor` (`mysql.connector.cursor.MySQLCursor`): SQL cursor used to send queries to the DB
* Returns:
    * `None`

---

```python
database.list_database(cursor: mysql.connector.cursor.MySQLCursor)
```
Function used to list some elements in the database
* Parameters:
    * `cursor` (`mysql.connector.cursor.MySQLCursor`): SQL cursor used to send queries to the DB
* Returns:
    * `None`
---

```python
database.insert_data(cnx: mysql.connector.connection.MySQLConnection, cursor: mysql.connector.cursor.MySQLCursor)
```
Function used to insert data the DB
* Parameters:
    * `cnx` (`mysql.connector.connection.MySQLConnection`): SQL connexion used to commit or rollback changes
    * `cursor` (`mysql.connector.cursor.MySQLCursor`): SQL cursor used to send queries to the DB
* Returns:
    * `None`
---

```python
database.create_dataset(cursor: mysql.connector.cursor.MySQLCursor)
```
