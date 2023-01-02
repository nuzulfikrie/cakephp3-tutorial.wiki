## Summary of request life cycle

 summary of the request lifecycle:


![image](https://user-images.githubusercontent.com/5245744/210236221-19963416-0449-4634-9634-32f1d7a8863e.png)

<<<<<<< HEAD
1 - The webserver rewrite rules direct the request to webroot/index.php.

2 - Your Application is loaded and bound to an HttpServer.

3 - Your application’s middleware is initialized.

4 - A request and response is dispatched through the PSR-7 Middleware that your application uses. Typically this includes error trapping and routing

5 - If no response is returned from the middleware and the request contains routing information, a controller & action are selected.

6 - The controller’s action is called and the controller interacts with the required Models and Components.

7 - The controller delegates response creation to the View to generate the output resulting from the model data.

8 - The view uses Helpers and Cells to generate the response body and headers.

9 - The response is sent back out through the Middleware.

10 - The HttpServer emits the response to the webserver.
=======
    - The webserver rewrite rules direct the request to webroot/index.php.

    - Your Application is loaded and bound to an HttpServer.

    - Your application’s middleware is initialized.

    - A request and response is dispatched through the PSR-7 Middleware that your application uses. Typically this includes error trapping and routing.

    - If no response is returned from the middleware and the request contains routing information, a controller & action are selected.

    - The controller’s action is called and the controller interacts with the required Models and Components.

    - The controller delegates response creation to the View to generate the output resulting from the model data.

    - The view uses Helpers and Cells to generate the response body and headers.

    - The response is sent back out through the Middleware.

    - The HttpServer emits the response to the webserver.
>>>>>>> 2b1828909ee7fc7013942df147bfbc6c1daaa00d


There are several other steps that may occur during the request lifecycle, such as handling middleware, loading plugins, and executing before/after filters.