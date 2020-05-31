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


**User Table**

* id: INTEGER PRIMARY KEY
* username: STRING
* password: STRING
* role: INTEGER
* org_unit: STRING
