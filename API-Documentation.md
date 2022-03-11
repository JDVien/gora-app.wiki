# API-Routes

This web app uses the following API routes to dynamically update the page within certain features in a manner that simulates a single-page app experience for the user.

## Questions
* A logged in user may delete their own questions without causing a redirect or refresh of the list of visible questions
  * `DELETE /questions/:id`
* A logged in user may update their own questions without causing a redirect or refresh of the list of visible questions
  * `PUT /questions/:id`

## Answers
* A logged in user may delete their own answers without causing a redirect or refresh of the list of visible questions
  * `DELETE /questions/:id/answers/:id`
* A logged in user may update their own answers without causing a redirect or refresh of the list of visible questions
  * `PUT /questions/:id/answers/:id`

## Comments
* A logged in user may delete their own comments without causing a redirect or refresh of the list of visible questions
  * `DELETE /questions/:id/comments`
* A logged in user may update their own answers without causing a redirect or refresh of the list of visible questions
  * `PUT /questions/:id/comments/:id`

## Upvotes
* A logged in user can upvote an answer or an associated comment. Conversely, a logged in user can remove their own upvote from a previously upvoted answer or comment without causing a page redirect or refresh.
  * `POST /questions/:id/upvotes`
  * `DELETE /questions/:id/upvotes`
  * `POST /questions/:id/comments/:id/upvotes`
  * `DELETE /questions/:id/comments/:id/upvotes`
