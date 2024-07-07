# User-facing routes
---
## `/`

### Landing page (Unauthenticated user)

This page displays a landing page that contains the login form. 

* `GET /`
* `POST /`

### User Dashboard (Authenticated user) Feature coming soon

This page displays the user dashboard. It displays main components to the web application. 
> Users should be automatically directed here if they are logged in. 

* `GET /`
---
## Recent Activities 

### `/recentActivities`

This page shows all recent payment updates for the user. 

* `GET /recentActivities`
---
## Expenses

### `/expenses`

This page displays components related to expenses. Users can create and manage expenses on this page.  

* `GET /expenses`
* `POST /expenses` (Modal component)
---
## Expenses Details

### `/expenses/:expenseId`

This page displays components for expense details. Users can update and manage specific expenses on this page.  

* `GET /expenses/:expenseId`
* `UPDATE /expenses/:expenseId` (Modal component)
* Comment Components and Modals (Full CRUD)
---
## Account Management

## `/account`

This page displays several information categories in one page: profile settings (user information), notifications, and privacy & security.

* `GET /account/settings`
* `UPDATE /account/settings`
---
## Other components
---
### Top navigation bar 

* Account Management Modal 
---
### Create expense modal
* Create child expense 
### Update expense modal
* Create child expense 
* Update root expense information
---
### Sidebar

* Friends list 
* Social Media links


