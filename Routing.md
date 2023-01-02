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