## **Database Structure**

**Exception Table**

* id: INTEGER PRIMARY KEY
* source: STRING
* category: STRING
* description: INTEGER
* timestamp: DATE TIME
* severity: INTEGER
* business_component: STRING
* org_unit: STRING
* status : INTEGER
* status_update_time : DATE TIME
* comment : STRING

**User Table**

* id: INTEGER PRIMARY KEY
* username: STRING
* password: STRING
* role: INTEGER
* org_unit: STRING
