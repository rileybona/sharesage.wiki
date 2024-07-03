# API-Routes

This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.


## Users (login / logout)

---

## Root Expenses

These route endpoints handle operations related to expenses (FULL CRUD). It also handles other operations that are related to specific expense ids, such as adding, updating, payees and comments.

> **_AUTH REQUIRED:_**  user must be logged in and associated to an expense

> **_PROPER AUTH REQUIRED:_**  user must be logged in and is the owner of the current expense
* `GET /expenses` (get all expenses related to user) `AUTH REQUIRED`
* `GET /expenses/:expenseId` (get details of an expense) `AUTH REQUIRED`
* `POST /expenses` (post a new expense) `AUTH REQUIRED`
* `UPDATE /expenses/:expenseId` (update a new expense) `PROPER AUTH REQUIRED`
* `DELETE /expenses/:expenseId` (delete an  existing expense) `PROPER AUTH REQUIRED`

---

## Child Expenses

These routes handle operations related to child expenses. 

* `GET /expenses/:expenseId/payees` (get all payees associated with an expense) `AUTH REQUIRED`
* `POST /expenses/:expenseId/payees` (add an user to an existing expense) `PROPER AUTH REQUIRED`
#### BONUS
> **_AUTH REQUIRED:_**  user must be logged in and associated to an expense
* `UPDATE /expenses/:expenseId/payees` (add an user to an existing expense) `PROPER AUTH REQUIRED`
> This route adds a user to an existing expense and updates all related child_expenses of other users
* `DELETE /expenses/:expenseId/payees/:payeeId` (add an user to an existing expense) `PROPER AUTH REQUIRED`


---
## Comments

These route endpoints handle oprations related to comments, such as updating, deleting, managing comments related to any expense.

> **_AUTH REQUIRED:_**  user must be logged in and associated to an expense

> **_PROPER AUTH REQUIRED:_**  user must be logged in and is the owner of queried comment
* `GET /expenses/:expenseId/comments` (view comments associated with an expense) `PROPER AUTH REQUIRED`
* `POST /expenses/:expenseId/comments` (post a comment associated with an expense) `PROPER AUTH REQUIRED`
* `UPDATE /comments/:commentId` (update an existing comment) `PROPER AUTH REQUIRED`
* `DELETE /comments/:commentId` (delete an existing comment) `PROPER AUTH REQUIRED`

---
## Payments

> **_PROPER AUTH REQUIRED:_**  user must be logged in and is the owner of the current child_expense 
* `GET /expenses/:root_expenseId/payments` (get all payments towards an expense) `AUTH REQUIRED`
* `GET /payments/current` (get all your payments) `AUTH REQUIRED`
* `POST /expenses/:id/payments` (post a new expense) `AUTH REQUIRED`

## Features coming soon
---
## Friends 
* `POST /friends` (this route adds friends when creating an expense) `AUTH REQUIRED`
* `GET /friends` (gets all friends) `AUTH REQUIRED`
