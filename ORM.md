## Cakephp ORM

CakePHP 3's ORM (object-relational mapper) provides a more abstracted and safer way to perform database operations than using raw SQL queries.

To insert a new record using the ORM, you can use the `save()` method of the model class. For example:


## insert data
```
$postsTable = TableRegistry::get('Posts');
$post = $postsTable->newEntity();
$post->title = 'New Post';
$postsTable->save($post);

```

This will create a new `Post` entity with the title "New Post", and save it to the `posts` table.

To update an existing record using the ORM, you can use the `save()` method with an entity that has a populated `id` field. For example:


## update data
```
$postsTable = TableRegistry::get('Posts');
$post = $postsTable->get(1);
$post->title = 'Updated Title';
$postsTable->save($post);

```


## delete data

This will retrieve the `Post` entity with the ID 1, update the `title` field, and save the changes to the `posts` table.

To delete a record using the ORM, you can use the `delete()` method of the model class. For example:



```
$postsTable = TableRegistry::get('Posts');
$post = $postsTable->get(1);
$postsTable->delete($post);

```

This will retrieve the `Post` entity with the ID 1 and delete it from the `posts` table.