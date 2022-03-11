# Questions
## Read
* As a user or demo user, I can navigate to a page that displays a sampling of recent Questions.

  * so that I can see the most recent Questions

Acceptance Criteria:

* There should be a nav link to login/signup page
* The list of Questions should be easy to read and tell apart from one another
* Each Question should include a link to that Question's single resource page (/questions/:id)

## Create
* As a logged in user, I can create a new Question
  * so that I can get an answer to my question
* As a logged in user, I can answer a Question
* As a guest user, I can only view questions and answers

Acceptance Criteria:

* There should be a button in the nav bar to take me to a form for creating a new Question
* The form should clearly indicate what information is necessary
* If the form is submitted with invalid data, the form should re-render with error messages
* If the form is submitted correctly, I should be redirected to the questions page

## Update
* As a logged in user, I can edit my Questions
  * so that I can get a better answer to my question
* As a logged in user, I can edit my answers

Acceptance Criteria:

* There should be a edit on each question (that the logged in user owns) to display an edit form for the post
* When submitted, an edited post should change without refreshing the page
* Form should be pre-filled with current post content
Image link field should be optional
* If the form is submitted with invalid data, the form should re-render with error messages
  * Post must have at least one character
* If the form is submitted correctly, I should be redirected to the questions page

## Delete
* As a logged in user, I can delete my own questions, answers, and comments
  * so that I can remove my own content if I prefer

Acceptance Criteria: 
* Questions by the logged in user should display a delete button
* Confirm that user wants to delete
* Deleted posts should be removed from list without causing a refresh