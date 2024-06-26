# API-Routes

This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.


## Users (login / logout)

---

## Expenses

### `/expenses`

These route endpoints handle operations related to expenses (FULL CRUD). It also handles other operations that are related to specific expense ids, such as adding, updating, payees and comments. 

> **_AUTH REQUIRED:_** : user must be logged in and associated to an expense 

> **_PROPER AUTH REQUIRED:_** : user must be logged in and is the owner of the current expense
* `GET /expenses/:expenseId` (get details of an expense) [AUTH REQUIRED]
* `POST /expenses/:expenseId` (post a new expense) [AUTH REQUIRED]
* `UPDATE /expenses/:expenseId` (update a new expense) [PROPER AUTH REQUIRED]
* `DELETE /expenses/:expenseId` (delete an  existing expense) [PROPER AUTH REQUIRED]
* Payments routes will be added later
* `GET /expenses/:expenseId/payees` (get all payees associated with an expense) [AUTH REQUIRED]
* `POST /expenses/:expenseId/payees` (add an user to an existing expense) [PROPER AUTH REQUIRED]
> **_AUTH REQUIRED:_** : user must be logged in and associated to an expense

> **_PROPER AUTH REQUIRED:_** : user must be logged in and is the owner of queried comment 
* `GET /expenses/:expenseId/comments` (get all/filtered comments to an existing expense) [AUTH REQUIRED]
* `POST /expenses/:expenseId/comments` (post a comment to an existing expense) [AUTH REQUIRED]

---
## Comments

### `/comments`

These route endpoints handle oprations related to comments, such as updating, deleting, managing comments related to any expense. 

> **_AUTH REQUIRED:_** : user must be logged in and associated to an expense

> **_PROPER AUTH REQUIRED:_** : user must be logged in and is the owner of queried comment 
* `UPDATE /comments/:commentId` (update an existing comment) [PROPER AUTH REQUIRED]
* `DELETE /comments/:commentId` (delete an existing comment) [PROPER AUTH REQUIRED]

---
## Payments

### `/payments`




