# User Stories

## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a page displaying the landing page.
      * So that I can easily log out to keep my information secure.

### Account Profile

* As a logged in user, I want to see details of my profile.
  * While on any page of the site:
    * I can click on my profile picture.
      * So that I can view the information that I have for ShareSage.


## Expenses

### Manage Expenses
* As a logged in user, I want to see all my expenses.
  * While I'm on the `/expenses` and `/activities` page:
    * I can see a list of expenses assigned to me.
      * So that I can manage what I paid and what I owe my friends.

### Create Expenses
* As a logged in user, I want a button to post a new expense.
  * While I'm on the `/expenses` page:
    * I can create an expense and split it with other users.
      * So that I can share the bill with my friends.

### Update Expenses
* As a logged in user, I want to be able to update an expense I created.
  * While I'm on the `/expenses`, `/expenses/:id` page:
    * I can click "edit expense" to make a change to an expense I posted.
      * So that when I made a mistake, I can change it accordingly.

### Delete Expenses
* As a logged in user, I want to be able to delete my expense by clicking a Delete button associated with my expense.
  * While I'm on the `/expenses`, `/expenses/:id` page:
    * I can click "delete expense" to make a permanently delete an expense I posted.
      * So that if my friends repaid me in some other way, I can forgive the debt.

## Comments

###  View Comments
* As a logged in user, I want to see all comments on expenses I'm part of.
  * While I'm on the `/expenses/:id` page:
    * I can see a list of comments regarding the expense.
      * So that I can see if anyone has something to say about the expense.

###  Create Comments
* As a logged in user, I want to post a comment on expenses I'm part of.
  * While I'm on the `/expenses/:id` page:
    * I can write and submit a comment.
      * So that I can let my friends know when I can pay the expense.

###  Update Comments
* As a logged in user, I want to update my comment on an expense.
  * While I'm on the `/expenses/:id` page:
    * I can click on "edit" to make changes to my comment that I posted.
      * So that I can fix any errors I made in my comment.

### Delete Comments
* As a logged in user, I want to delete my comment on an expense.
  * While I'm on the `/expenses/:id` page:
    * I can click on "delete" to permanently delete my comment that I posted.
      * So that when my comment is not relevant anymore, I can remove it.

## Payments

### View Payments
* As a logged in user, I want to see all prior and pending payments.
  * While I'm on the `/expenses`, `/activities`, or `/dashboard` page:
    * I can see a list of payments that are paid and pending and a net difference of what is owed to me.
      * So that I can see if there are outstanding costs that I owe my friends or my friends owe me.

### Settle Payments
* As a logged in user, I want be able to make a payment.
  * While I'm on the `/expenses`, `/expenses/:id` page:
    * I can click on a "settle up" button to make a payment.
      * So that I can pay my friends what they are owed.

## Friends

### View All Friends
* As a logged in user, I want be able to see all my friends.
  * While I'm anywhere on the website:
    * I can see a list of friends.
      * So that I can see all my friends who are using the app.
    * I can click on view more below that list:
      * So that I can see more friends if the list is too long.

### Add Friends
* As a logged in user, I want be able to add friends.
  * While I'm adding an expense:
    * MY friends are automatically added to my friend's list.
      * So that I can add friends to share my expenses with in the future.

### Remove Friends
* As a logged in user, I want be able to remove friends.
  * While I'm on `/friends/:userId`:
    * I can click on a remove friend" button to remove my friends.
      * So when a person is out of my life, I don't have to see them on the app.
