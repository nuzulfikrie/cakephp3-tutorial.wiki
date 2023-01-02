## Guide on performing SQL queries

To perform raw SQL queries in CakePHP 3, you can use the `Connection` class and the `execute()` method.

For example, the following code will execute a SELECT query and return the results:

```

```

```
$conn = ConnectionManager::get('default');
$results = $conn->execute('SELECT * FROM posts')->fetchAll('assoc');

```

The `execute()` method returns a `StatementInterface` object, which provides methods for fetching the results of the query. In the example above, the `fetchAll()` method is used to retrieve all rows as an associative array.

You can also use placeholders in your SQL queries to safely pass in values. For example:

```

```

```
$conn = ConnectionManager::get('default');
$stmt = $conn->prepare('SELECT * FROM posts WHERE id = :id');
$stmt->bindValue('id', 1, 'integer');
$results = $stmt->execute()->fetchAll('assoc');

```

This will execute a SELECT query with a placeholder for the `id` value, and bind the value `1` as an integer.

Note that it is generally recommended to use the ORM (object-relational mapper) provided by CakePHP 3 to interact with the database, as it provides a more abstracted and safer way to perform database operations. Raw SQL queries should only be used when necessary.


## Performing Edit queries

To perform an UPDATE query using raw SQL in CakePHP 3, you can use the `Connection` class and the `execute()` method.

For example, the following code will update a row in the `posts` table:

```

```

```
$conn = ConnectionManager::get('default');
$stmt = $conn->prepare('UPDATE posts SET title = :title WHERE id = :id');
$stmt->bindValue('title', 'New Title', 'string');
$stmt->bindValue('id', 1, 'integer');
$stmt->execute();

```

This will execute an UPDATE query with placeholders for the `title` and `id` values, and bind the appropriate values as a string and an integer, respectively.

Note that it is generally recommended to use the ORM (object-relational mapper) provided by CakePHP 3 to interact with the database, as it provides a more abstracted and safer way to perform database operations. Raw SQL queries should only be used when necessary.


## Performing Delete queries

To perform a DELETE query using raw SQL in CakePHP 3, you can use the `Connection` class and the `execute()` method.

For example, the following code will delete a row in the `posts` table:

```

```

```
$conn = ConnectionManager::get('default');
$stmt = $conn->prepare('DELETE FROM posts WHERE id = :id');
$stmt->bindValue('id', 1, 'integer');
$stmt->execute();

```

This will execute a DELETE query with a placeholder for the `id` value, and bind the value `1` as an integer.

Note that it is generally recommended to use the ORM (object-relational mapper) provided by CakePHP 3 to interact with the database, as it provides a more abstracted and safer way to perform database operations. Raw SQL queries should only be used when necessary.

I hope this helps! Let me know if you have any further questions.