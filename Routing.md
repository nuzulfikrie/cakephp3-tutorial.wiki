## Cakephp routing basics

CakePHP 3 uses a routing system to map URLs to controller actions. This allows you to create clean, human-readable URLs for your application.

To set up routing in CakePHP 3, you will need to modify the `config/routes.php` file. This file defines the rules for matching incoming URLs to controller actions.

The basic structure of a route in CakePHP 3 is as follows:

```
Copy code$routes->connect('/route/pattern', ['controller' => 'ControllerName', 'action' => 'ActionName']);

```

This route will match any incoming URL that starts with `/route/pattern`, and will call the `ActionName` action of the `ControllerName` controller.

For example, the following route will match the URL `/posts/view/1` and call the `view` action of the `Posts` controller:

```
Copy code$routes->connect('/posts/view/:id', ['controller' => 'Posts', 'action' => 'view'], ['pass' => ['id']]);

```

The `:id` in the route pattern is a placeholder for a variable. The `'pass' => ['id']` option tells CakePHP to pass this variable as an argument to the controller action. In this case, the `view` action of the `Posts` controller will receive the value of `id` as its first argument.

You can also use regular expressions to match more complex routes. For example, the following route will match URLs of the form `/posts/view/YYYY-MM-DD`:

```
Copy code$routes->connect(
    '/posts/view/:date',
    ['controller' => 'Posts', 'action' => 'view'],
    ['pass' => ['date'], 'date' => '\d{4}-\d{2}-\d{2}']
);

```

The `'date' => '\d{4}-\d{2}-\d{2}'` option tells CakePHP to only match URLs with a date in the format `YYYY-MM-DD`.

You can also use the `$routes->resources()` method to automatically generate routes for a RESTful resource. For example, the following code will generate the following routes:

```
Copy code$routes->resources('Posts');

```

| Method | URL | Action |
| --- | --- | --- |
| GET | /posts | index |
| GET | /posts/add | add |
| POST | /posts | create |
| GET | /posts/:id | view |
| GET | /posts/:id/edit | edit |
| PUT | /posts/:id | update |
| DELETE | /posts/:id | delete |

That's it! You now know the basics of routing in CakePHP 3.

## Routing advanced

1.  Named routes:

You can give your routes names using the `'_name'` option. This allows you to reference the route by name in your application, rather than by URL pattern.

For example:

```
Copy code$routes->connect(
    '/posts/view/:id',
    ['controller' => 'Posts', 'action' => 'view'],
    ['pass' => ['id'], '_name' => 'view_post']
);

```

You can then generate URLs for this route using the `Url::build()` method:

```
Copy codeecho $this->Url->build('view_post', ['id' => 1]); // Outputs '/posts/view/1'

```

2.  Redirect routes:

You can use the `$routes->redirect()` method to create a route that redirects to another URL. This is useful for creating permanent redirects (301) or temporary redirects (302).

For example:

```
Copy code$routes->redirect('/old-url', '/new-url', ['status' => 301]);

```

This will redirect all requests to `/old-url` to `/new-url` with a status code of 301 (permanent redirect).

3.  Route scoping:

You can group routes together using route scoping. This allows you to apply common options and constraints to a group of routes.

For example:

```
Copy code$routes->scope('/admin', function (RouteBuilder $builder) {
    $builder->connect('/users', ['controller' => 'Users', 'action' => 'index']);
    $builder->connect('/users/add', ['controller' => 'Users', 'action' => 'add']);
    $builder->connect('/users/:id', ['controller' => 'Users', 'action' => 'view'], ['pass' => ['id']]);
});

```

This will create the following routes:

-   `/admin/users`
-   `/admin/users/add`
-   `/admin/users/:id`

4.  Route extensions:

You can use route extensions to match URLs with a specific file extension, such as `.json` or `.xml`. This is useful for creating API routes that return data in different formats.

For example:

```
Copy code$routes->extensions(['json']);
$routes->connect('/api/posts', ['controller' => 'Posts', 'action' => 'index'], ['_ext' => 'json']);

```

This will match the URL `/api/posts.json` and call the `index` action of the `Posts` controller. The controller action can then use the `_ext` request variable to determine the desired output format.

## Routing to external link

To create a route that redirects to an external URL, you can use the `$routes->redirect()` method with a fully qualified URL as the destination. For example:

```
Copy code$routes->redirect('/external', 'https://www.example.com/', ['status' => 302]);

```

This will create a route that redirects all requests to `/external` to the URL `https://www.example.com/` with a status code of 302 (temporary redirect).

Alternatively, you can create a controller action that simply redirects to the desired external URL. For example:

```
Copy codepublic function external()
{
    return $this->redirect('https://www.example.com/');
}

```

Then, you can create a route that points to this action:

```
Copy code$routes->connect('/external', ['controller' => 'Pages', 'action' => 'external']);

```

This will create a route that redirects all requests to `/external` to the URL `https://www.example.com/`.

## Routing patterns and parameters

You can use regular expressions to define constraints for route variables that match specific character patterns. For example, the following route will only match URLs with an `slug` parameter that consists of lowercase letters, digits, and hyphens:
```
$routes->connect(
    '/posts/view/:id',
    ['controller' => 'Posts', 'action' => 'view'],
    ['pass' => ['id'], 'id' => '\d+']
);

```

The `'id' => '\d+'` option specifies a regular expression constraint for the `id` parameter. The `\d+` pattern matches one or more digits.

You can also use the `$routes->pattern()` method to define global constraints that apply to all route variables. For example:

```
Copy code$routes->pattern('id', '\d+');

$routes->connect('/posts/view/:id', ['controller' => 'Posts', 'action' => 'view'], ['pass' => ['id']]);
$routes->connect('/comments/view/:id', ['controller' => 'Comments', 'action' => 'view'], ['pass' => ['id']]);

```

In this example, the `id` parameter will be constrained to match one or more digits in both routes.
```
Copy code$routes->connect(
    '/posts/view/:slug',
    ['controller' => 'Posts', 'action' => 'view'],
    ['pass' => ['slug'], 'slug' => '[a-z0-9-]+']
);

```

The `'slug' => '[a-z0-9-]+'` option specifies a regular expression constraint for the `slug` parameter. The `[a-z0-9-]+` pattern matches one or more characters that are lowercase letters, digits, or hyphens.

You can also use the `$routes->pattern()` method to define global constraints that apply to all route variables. For example:

```
Copy code$routes->pattern('slug', '[a-z0-9-]+');

$routes->connect('/posts/view/:slug', ['controller' => 'Posts', 'action' => 'view'], ['pass' => ['slug']]);
$routes->connect('/categories/view/:slug', ['controller' => 'Categories', 'action' => 'view'], ['pass' => ['slug']]);

```

In this example, the `slug` parameter will be constrained to match one or more lowercase letters, digits, or hyphens in both routes.
