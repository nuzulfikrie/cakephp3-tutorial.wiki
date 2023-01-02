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
## more ORM notes

This will retrieve the `Post` entity with the ID 1 and delete it from the `posts` table.


- You can use the `find()` method of the model class to retrieve records from the database. The `find()` method takes a "finder" type as its first argument, which determines how the records will be retrieved. Some common finder types are:
- `'all'`: Retrieve all matching records.
- `'list'`: Retrieve a list of records as an associative array, with the primary key as the key and a specified field as the value.
- `'first'`: Retrieve the first matching record.
- `'count'`: Count the number of matching records.

For example:



```
$postsTable = TableRegistry::get('Posts');

// Retrieve all posts
$posts = $postsTable->find('all');

// Retrieve a list of posts as an associative array
$postsList = $postsTable->find('list', [
    'keyField' => 'id',
    'valueField' => 'title'
]);

// Retrieve the first post
$firstPost = $postsTable->find('first');

// Count the number of posts
$postCount = $postsTable->find('count');

```

- You can use the `query()` method of the model class to create a custom finder method. For example:



```
class PostsTable extends Table
{
    public function findRecent(Query $query, array $options)
    {
        return $query
            ->where([
                'created >=' => date('Y-m-d', strtotime('-1 week'))
            ]);
    }
}

```

This will create a custom finder method called `findRecent` that retrieves only posts created within the past week. You can use it like this:



```
$postsTable = TableRegistry::get('Posts');
$recentPosts = $postsTable->find('recent');

```

- You can use the `patchEntity()` and `patchEntities()` methods of the model class to update multiple fields at once. For example:



```
$postsTable = TableRegistry::get('Posts');
$post = $postsTable->get(1);
$post = $postsTable->patchEntity($post, [
    'title' => 'Updated Title',
    'body' => 'Updated Body'
]);
$postsTable->save($post);
```