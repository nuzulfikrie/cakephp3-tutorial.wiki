## Cakephp Convetions



CakePHP 3 follows several conventions to help developers create applications more quickly and easily. These conventions cover topics such as file and directory structure, naming, and organization.

Here are some examples of CakePHP conventions:

- File and directory structure:
    - Controllers are stored in the `src/Controller` directory.
    - Models are stored in the `src/Model` directory.
    - Views are stored in the `src/Template` directory.
    - Templates are stored in the `src/Template/{ControllerName}` directory.
    - Plugins are stored in the `plugins` directory.
- Naming:
    - Table classes are named in the singular form, such as `Post` for the `posts` table.
    - Model classes are named in the singular form, such as `Post` for the `posts` model.
    - Controller classes are named in the plural form, such as `PostsController` for the `posts` controller.
    - View templates are named after the corresponding action method, such as `add.ctp` for the `add()` action method.
- Organization:
    - Model classes should contain code related to the data model, such as database queries and association management.
    - Controller classes should contain code related to handling requests and rendering views.
    - View templates should contain code related to generating the HTML response.

## Cakephp 3 model conventions

CakePHP 3 has several conventions for models:

- Table classes are named in the singular form, such as `Post` for the `posts` table.
- Table classes should extend the `Table` class and be stored in the `src/Model/Table` directory.
- Table classes should define a `$table` property that is the name of the corresponding database table.
- Table classes should define a `$primaryKey` property that is the name of the primary key field of the table.
- Table classes should define associations using the `$belongsTo`, `$hasOne`, `$hasMany`, and `$belongsToMany` properties.

Here is an example of a model class in CakePHP 3:

```

```

```
class Post extends Table
{
    public $table = 'posts';
    public $primaryKey = 'id';

    public $belongsTo = [
        'User' => [
            'className' => 'User',
            'foreignKey' => 'user_id'
        ]
    ];
    public $hasMany = [
        'Comment' => [
            'className' => 'Comment',
            'foreignKey' => 'post_id'
        ]
    ];
}

```

This model represents a `Post` table with a `belongsTo` association to a `User` table and a `hasMany` association to a `Comment` table.