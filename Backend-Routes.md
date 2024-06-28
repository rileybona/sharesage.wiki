# API-Routes

This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.


## Users (login / logout)

---

## Expenses

These route endpoints handle operations related to expenses (FULL CRUD). It also handles other operations that are related to specific expense ids, such as adding, updating, payees and comments.

> **_AUTH REQUIRED:_**  user must be logged in and associated to an expense

> **_PROPER AUTH REQUIRED:_**  user must be logged in and is the owner of the current expense
* `GET /expenses/:expenseId` (get details of an expense) `AUTH REQUIRED`
* `POST /expenses/:expenseId` (post a new expense) `AUTH REQUIRED`
* `UPDATE /expenses/:expenseId` (update a new expense) `PROPER AUTH REQUIRED`
* `DELETE /expenses/:expenseId` (delete an  existing expense) `PROPER AUTH REQUIRED`
* Payments routes are listed below
* `GET /expenses/:expenseId/payees` (get all payees associated with an expense) `AUTH REQUIRED`
* `POST /expenses/:expenseId/payees` (add an user to an existing expense) `PROPER AUTH REQUIRED`
> **_AUTH REQUIRED:_**  user must be logged in and associated to an expense

> **_PROPER AUTH REQUIRED:_**  user must be logged in and is the owner of queried comment
* `GET /expenses/:expenseId/comments?queryItems=queryItems` (get all/filtered comments to an existing expense) `AUTH REQUIRED`
* `POST /expenses/:expenseId/comments` (post a comment to an existing expense) `AUTH REQUIRED`

---
## Comments

These route endpoints handle oprations related to comments, such as updating, deleting, managing comments related to any expense.

> **_AUTH REQUIRED:_**  user must be logged in and associated to an expense

> **_PROPER AUTH REQUIRED:_**  user must be logged in and is the owner of queried comment
* `GET /expenses/:expenseId/comments` (view comments associated with an expense) `PROPER AUTH REQUIRED`
* `POST /expenses/:expenseId/comments` (post a new comment to an expense)  `PROPER AUTH REQUIRED`
* `UPDATE /comments/:commentId` (update an existing comment) `PROPER AUTH REQUIRED`
* `DELETE /comments/:commentId` (delete an existing comment) `PROPER AUTH REQUIRED`

---
## Payments

> **_PROPER AUTH REQUIRED:_**  user must be logged in and is the owner of the current child_expense 
* `GET /expenses/:id/payments` (get all payments) `AUTH REQUIRED`
* `GET /payments/current` (get all your payments) `AUTH REQUIRED`
* `POST /expenses/:id/payments` (post a new expense) `AUTH REQUIRED`

