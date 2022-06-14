```python
create.create_classification_dataset(cursor: mysql.connector.cursor.MySQLCursor, data: dict)
```
Function used to create a classification dataset
* Parameters:
    * `cursor` (`mysql.connector.cursor.MySQLCursor`): SQL cursor used to send queries to the DB
    * `data` (`dict`): dataset descriptor from json file
* Returns:
    * `None`

---

```python
create.create_detection_dataset(cursor: mysql.connector.cursor.MySQLCursor, data: dict)
```
Function used to create a detection dataset
* Parameters:
    * `cursor` (`mysql.connector.cursor.MySQLCursor`): SQL cursor used to send queries to the DB
    * `data` (`dict`): dataset descriptor from json file
* Returns:
    * `None`

---
```python
create.create_segmentation_dataset(cursor: mysql.connector.cursor.MySQLCursor, data: dict)
```

---

```python
create.__execute_query_for_label_selection(cursor: mysql.connector.cursor.MySQLCursor, className: str):
```
**Private Function**
Function used to execute a query on the database in order to select the label for dataset creation
* Parameters:
    * `cursor` (`mysql.connector.cursor.MySQLCursor`): SQL cursor used to send queries to the DB
    * `data` (`dict`): dataset descriptor from json file
* Returns:
    * `None`

---

```python
create.__execute_query_for_image_size(cursor: mysql.connector.cursor.MySQLCursor, imagePath: str)
```
**Private Function**
Function used to execute a query on the database in order to get the image size for dataset creation
* Parameters:
    * `cursor` (`mysql.connector.cursor.MySQLCursor`): SQL cursor used to send queries to the DB
    * `data` (`dict`): dataset descriptor from json file
* Returns:
    * `None`
