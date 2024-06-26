# User-facing routes
---
## `/login`

### Log in page

This page displays a log in form

* `GET /login`
* `POST /login`
---
## `/signup`

### Sign up page

This page displays a signup form.

* `GET /signup`
* `POST /signup`
---
## `/`

### Landing Page

This page displays the landing page, containing links to sign-in and sign-up. 

* `GET /`
---
## `/dashboard`

### User Dashboard 

This page displays the user dashboard. It displays main components to the web application. 
> Users should be automatically directed here if they are logged in. 

* `GET /dashboard`
---
## Recent Activities 

This page shows all activities related to the user, including expense updates, payment updates, etc. 

* `GET /activities`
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
### Friends modal components
---
### Sidebar

* Friends list 
* Social Media links


