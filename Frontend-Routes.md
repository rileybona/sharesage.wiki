# User-facing routes

## `/login`

### Log in page

This page displays a log in form

* `GET /login`
* `POST /login`

## `/signup`

This page displays a signup form.

### Sign up page

* `GET /signup`
* `POST /signup`

## `/`

This page displays the landing page, containing links to sign-in and sign-up. 

* `GET /`

## `/dashboard`

This page displays the user dashboard. It displays main components to the web application. 
> Users should be automatically directed here if they are logged in. 

* `POST /fauxtweets`

## `/fauxtweets/:id`

This page displays individual FauxTweets with associated FauxComments and FauxLikes, as well as a navigation bar with login/signup or logout buttons.  If the logged in user owns the FauxTweet, this page also displays an update and delete button.  Logged in users can FauxLike the FauxTweet and FauxComments on this page, and can post FauxComments.  The logged in owners of those FauxComments can update or delete them.

* `GET /fauxtweets/:id`
* `POST /fauxtweets/:id/fauxlikes`
* `DELETE /fauxtweets/:id/fauxlikes`
* `POST /fauxtweets/:id/fauxcomments`
* `DELETE /fauxtweets/:id/fauxcomments`