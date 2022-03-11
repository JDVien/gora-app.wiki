
## /login
This page displays a log in form
* `GET /login`
* `POST /login`
___________________
## /signup
This page displays a signup form
* `GET /signup`
* `POST /signup`
___________________
## /
This page displays the ___ most recent Gora Questions and optionally the upvotes as well as a navigation bar with login/signup buttons. Each Gora Question has an update and delete button if it belongs to the currently logged in user. Logged in users will have a nav bar option to ask question, answer to questions and comment on answers.
* `GET /`
* `POST /questions/:id/upvotes`
* `DELETE /questions/:id/upvotes`
___________________
## /questions/:id
This page will display the Gora question with associated answers and upvotes, as well as a navigation with login/signup buttons or logout buttons. If the logged in user owns the question, this page also displays an update and delete button. Logged in users can upvote the question and post an answer on this page. The logged in owner of the answers or comments can update or delete them.
* `GET /questions/:id`
* `POST /questions/:id/upvotes`
* `DELETE /questions/:id/upvotes`
* `POST /questions/:id/comments`
* `DELETE /questions/:id/comments`