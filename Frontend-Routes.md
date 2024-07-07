# User-facing routes
---
## `/`

### Landing page (Unauthenticated user)

This page displays a landing page that contains the login form. 

* `GET /`
* `POST /`

### Dashboard (Authenticated user) Feature coming soon

### User Dashboard 

This page displays the user dashboard. It displays main components to the web application. 
> Users should be automatically directed here if they are logged in. 

* `GET /`
---
## Recent Activities 

This page shows all recent payment updates for the user. 

* `GET /recentActivities`
---
## Expenses

### `/expenses`

This page displays components related to expenses. Users can create and manage expenses on this page.  

* `GET /expenses`
* `GET /expenses/:expenseId`
* `POST /expenses/:expenseId`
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


