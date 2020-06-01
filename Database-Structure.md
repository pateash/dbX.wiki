## **Database Structure**

**Exception Table**

* id: INTEGER PRIMARY KEY
* source: STRING
* category: STRING
* description: STRING
* timestamp: DATE TIME
* severity: STRING 
* business_component: STRING
* org_unit: STRING
* status : STRING
* status_update_time : DATE TIME
* comment : STRING
* user_id: INTEGER

***

**User Table**

* id: INTEGER PRIMARY KEY
* username: STRING
* password: STRING
* role: STRING
* org_unit: STRING
* is_approved: INTEGER

***

**ORG UNITS**

* id: INTEGER PRIMARY KEY
* name: STRING

***

**Audits**

* id: INTEGER PRIMARY KEY
* exception_id: INTEGER
* source: STRING
* category: STRING
* description: STRING
* timestamp: DATE TIME
* severity: STRING 
* business_component: STRING
* org_unit: STRING
* status : STRING
* status_update_time : DATE TIME
* comment : STRING
* user_id: INTEGER
