```python
insertion.insert_dataset(cursor: mysql.connector.cursor.MySQLCursor, name: str, type: int) -> bool
```
Function used to add an entry in the dataset table
* Parameters:
    * `cursor` (`mysql.connector.cursor.MySQLCursor`): SQL cursor used to send queries to the DB
    * `name` (`str`): Dataset name
    * `type` (`int`): Dataset type, 0 -> classification, 1 -> detection and 2 -> segmentation
* Returns:
    * `bool`

---

```python
insertion.insert_class(cursor: mysql.connector.cursor.MySQLCursor, name: str) -> bool
```
Function used to add an entry in the class table
* Parameters:
    * `cursor` (`mysql.connector.cursor.MySQLCursor`): SQL cursor used to send queries to the DB
    * `name` (`str`): Class name
* Returns:
    * `bool`

---

```python
insertion.insert_image(cursor: mysql.connector.cursor.MySQLCursor, path: str, dataset_name: str) -> bool
```
Function used to add an entry in the class table
* Parameters:
    * `cursor` (`mysql.connector.cursor.MySQLCursor`): SQL cursor used to send queries to the DB
    * `path` (`str`): Absolute path to the image
    * `dataset_name` (`str`): Dataset Name
* Returns:
    * `bool`

---

```python
insertion.insert_label(cursor: mysql.connector.cursor.MySQLCursor, path: str, class_name: str, type: int, points: str) -> bool
```
Function used to add an entry in the label table
* Parameters:
    * `cursor` (`mysql.connector.cursor.MySQLCursor`): SQL cursor used to send queries to the DB
    * `path` (`str`): path to the image
    * `class` (`str`): class name for the label
    * `type` (`int`): label type, 0 -> classification, 1 -> detection and 2 -> segmentation
    * `points` (`str`): points for bbox and segmentation label (`"no points"` if it is a classification label)
* Returns:
    * `bool`
