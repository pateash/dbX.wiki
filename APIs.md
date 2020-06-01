## API

**Post New Exception**
* Method : POST
* URL: "/exception"
* Request: JSON exception
* Response: 1. Success - 200/OK  2. Failure - 500/ERROR
* Authentication: True

**Get Exceptions**
* Method : GET
* URL: "/exception"
* Request: Filter Query By - status, date, etc.
* Response: 1. Success - 200/OK  2. Failure - 500/ERROR
* Authentication: True

**User-Login**
* Method : POST
* URL: "/login"
* Request: username, password
* Response: 1. Success - 200/Token 2. Failure - 500/ERROR
* Authentication: False 

**User-Registration**
* Method : POST
* URL: "/register"
* Request: username, password, org_unit
* Response: 1. Success - 200/OK 2. Failure - 500/ERROR
* Authentication: False 

**User**
* Method : GET
* URL: "/users"
* Request:
* Response: 1. Success - 200/Users 2. Failure - 500/ERROR
* Authentication: Admin Only 

**Approve User**
* Method : PATCH
* URL: "/users"
* Request: User Id
* Response: 1. Success - 200/OK 2. Failure - 500/ERROR
* Authentication: Admin Only 

**Org Units**
* Method : GET
* URL: "/org_units"
* Request:
* Response: 1. Success - 200/Org Units 2. Failure - 500/ERROR
* Authentication: Admin Only 

**Add Org Units**
* Method : POST
* URL: "/org_units"
* Request: Org Unit
* Response: 1. Success - 200/OK 2. Failure - 500/ERROR
* Authentication: Admin Only 

**Delete Org Units**
* Method : POST
* URL: "/org_units"
* Request: Org Unit ID
* Response: 1. Success - 200/OK 2. Failure - 500/ERROR
* Authentication: Admin Only 