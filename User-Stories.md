# 1. Login/Create User

### Read

- As a new user, I will automatically navigate to the login or sign-up page upon requesting the home URL.
- As a new user, if I have not entered valid credentials the application will inform me that my credentials are invalid.
- Upon successful login, I will be able to see all of my projects ordered by the due date.

Acceptance Criteria:

- There should be a form to input your email and password and a button to log in.
- There should be a button to sign up if you are not a user that will bring you to a signup form.
- Upon successful login, the projects should populate automatically by the due date.

### Create

- As a new user, I will be able to submit a new user sign-up form and create a new account.
- As a new user, I will not be able to make an account if my email is already in use.

Acceptance Criteria:

- There should be a button to submit a new user registration.
- Upon signing up I will be redirected to the project home page to start creating projects.
- If the input format of the signup form is incorrect I will be informed by the browser to input the correct format with examples of proper formatting.

# 2. Project

### Read

- As a logged-in user, I will be shown the project with the closest due date.
- As a logged-in user, I can navigate to a project I specifically choose in a menu that is organized by the project due date.
- As a logged-in user, I will be able to see all the tasks under the project.
- As a logged-in user, I can see a create contact button to add contacts.

Acceptance Criteria:

- There is a menu that shows all the user's projects that the user owns.
- There is a display showing the project that is the closest due date.

### Create

- As a logged-in user, I can create a new project with specific details about the project.

Acceptance Criteria:

- There will be a button at the bottom to create a project form.
- The form will validate certain requirements.
- Once all the details that are required are filled, there is a submit button to create the project.

### Update

- As a logged-in user, I can edit project details and add contacts.

Acceptance Criteria:

- There should be a button where I can edit the project details and bring me to a form to edit those details.
- There will also be a cancel button to stop editing the details.
- There will be another button to save the edits.

### Delete

- As a logged-in user, I can delete my project.

Acceptance Criteria:

- There should be a button where I can edit the project details and bring me to a form to edit those details.
- There will be a delete button and a confirmation to delete the project.

# 3. Task

### Read

- As a logged-in user, I will be able to see all my tasks under a project that was selected.
- As a logged-in user, I will be able to click a specific task to see the task details.

Acceptance Criteria:

- There will be a clickable nav bar separating in-progress tasks and completed tasks.
- The user will only see the task title, edit button, delete button, and completed check box.

### Create

- As a logged-in user, I will be able to create a new task with specified details.

Acceptance Criteria:

- There will be a button to create a new task.
- The form will validate certain requirements.

### Update

- As a logged-in user, I can edit the task.

Acceptance Criteria:

- There should be a button where I can edit the task details and bring me to a form to edit those details.
- There will also be a cancel button to stop editing the details.
- There will be another button to save the edits.

### Delete

- As a logged-in user, I can delete my task.

Acceptance Criteria:

- There should be a button where I can edit the task details and bring me to a form to edit those details.
- There will be a delete button and a confirmation to delete the task.

# 4. Search

### Read

- As a logged-in user, I will be able to search all my tasks in a selected project.

Acceptance Criteria:

- There will be a search bar for users to input search criteria.
- When users input the search values, the task list will dynamically filter through task-based search values.
- Users can search by task title or task tag.
