# Users

## SignUp
   * As an unregistered user I would like to be able to create an account on the website via a signup form
   * When on the signup form:
     * I would like to be able to enter a full name (first and last name) as my username
     * I would like to be able to enter an email
     * I would like to be able to enter a password
     * I would like for the site to automatically log me in once sign up is complete
   * When entering invalid data on the signup form:
     * I would like to be informed when I am entering invalid information so I can correct it before completing the signup process

### Acceptance Criteria
   * Upon successful creation of an account, the user will be redirected to their new dashboard
   * When entering invalid data error messages will be displayed near the field with invalid data
   * Error messages disappear as valid data is being inputted 

## LogIn
   * As a registered user I would like to be able to log in to my account via a login form
   * When on the login form:
     * I would like to be able to enter my email and password
     * I would like to be logged in and redirected to my user dashboard
   * When entering invalid data on the login form:
     * I would like to be informed when I am entering incorrect information so I can correct it before completing the login process

### Acceptance Criteria
   * Upon successful login the user will be redirected to their dashboard
   * When entering invalid data error messages will be displayed near the field with invalid data
   * Error messages disappear as valid data is being inputted

## Logout
   * As a logged-in user I would like to be able to log out of my account via an easily accessible button

### Acceptance Criteria
   * When logged in on viewing the dashboard a log-out button will be accessible to log out the user and redirect to the splash page

# Notebook

## Create Notebook
   * As a logged-in user I would like to be able to create notebooks and give them titles
## View Notebook
   * As a logged-in user I would like to have a central area to view all of my notebooks and access each one
## Edit Notebook
   * As a logged-in user I would like to edit the title of my notebooks and the contents of them (rearrange the notes inside or remove notes)
## Delete Notebook
   * As a logged-in user I would like to be able to delete a notebook but have it stored somewhere else in case I want to bring it back

### Acceptance Criteria
   * When a notebook is deleted it is relocated to the trash bin where it can be recovered or permanently deleted
   * A preview list of notebooks created should visible on the dashboard page
   * Clicking the notebook title takes you into that notebook to view its pages

# Notes

## Create Notes
   * As a logged-in user I would like to be able to create notes and add them to notebooks
## View Notes
   * As a logged-in user I would like to be able to view my notes in a central area
## Edit Notes
   * As a logged-in user I would like to be able to update my notes
## Delete Notes
   * As a logged-in user I would like to be able to delete my notes

### Acceptance Criteria
   * When a note is deleted it is relocated to the trash bin where it can be recovered or permanently deleted
   * A preview list of notes created should visible on the dashboard page
   * Clicking the note title takes you to that note to view and edit it

# Task List

## Create Task List
   * As a logged-in user I would like to be able to create a task with deadlines and add them to notebooks
## View Task List
  * As a logged-in user I would like to be able to view my task list in a central area
## Edit Task List
  * As a logged-in user I would like to be able to edit my task list and mark a task as completed
## Delete Task List
  * As a logged-in user I would like to be able to delete my task list and individual task

### Acceptance Criteria
   * When a task list is deleted it is relocated to the trash bin where it can be recovered or permanently deleted
   * A preview list of the task list created should visible on the dashboard page
   * Clicking the task list title takes you into that list to view and edit it

# Tags

## Create Tags
   * As a logged-in user I would like to be able to create tags for organizing
## View Tags
   * As a logged-in user I would like to be able to view my tags in a central area
## Edit Tags
   * As a logged-in user I would like to be able to edit my tag names
## Delete Tags
   * As a logged-in user I would like to be able to delete my tags

### Acceptance Criteria
   * When a tag is deleted a notification pops up to verify the deletion of the tag
   * A preview list of tags created and items associated with that tag should be visible on the dashboard page
   * Clicking the tag name takes you to see all the items associated with that tag name

# Trash

## Add items to the trash bin
  * As a logged-in user I can delete items elsewhere and they are added to the trash bin
## View items in the trash bin
  * As a logged-in user I can view items deleted to make a final decision regarding the items state
## Remove items from the trash bin
  * As a logged-in user I would like be able to delete items from the trash bin or put back in my notes, notebook, or task list

### Acceptance Criteria
   * When items are deleted they are relocated here where they can be recovered or permanently deleted
   * A preview list of items deleted can be viewed under this tab on the nav bar
   * Clicking the deleted items title takes you to that item to view its content and decide whether to delete permanently or recover