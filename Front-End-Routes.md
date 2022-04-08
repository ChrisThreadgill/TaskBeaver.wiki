# Front End Routes

# Modal login/sign-up
This page displays a log in form and a sign-up form.

Route to modal:
* ```GET /```

Routes from page:
* ```POST /login```
    - will redirect to user home page. (/:userId/)

Routes from page:
* ```POST /sign-up```
    - Will redirect to user home page. (/:userId/)

# Navbar
A navbar is displayed across all pages of the app, and contains links to:
* ```POST /logout```
    - After logout will redirect to the home page (modal).

# Projects List

Once User logs in, authentication is for that user.
* ``` GET /projects ```

Route to a specific project detail:
* ```GET /projects/:projectId```
* ``` POST /projects```


Routes from page:
* ```DELETE /projects/:projectId```
* ```PUT /projects/:projectId```

# Projects Details

* ``` GET /projects/:projectId ```

Route to create new task:
* ``` POST /tasks```

API Routes from page:
* ```DELETE /tasks/:taskId```
* ```PUT /tasks/:taskId```

# 404 Route

* ```GET /* ```
    - Will render an error page.
    - Will send a status code of 404 if none of these other routes are valid.
