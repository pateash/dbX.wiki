
**Exception data JSON attributes:**
Exception data will be in JSON format

* source: string
* category: string
* description: string
* severity: integer/string
* business_component: string 
* org_unit: string - validation against static DB
* technical_description: string

Example:
```
{
  "source": "App1",
  "category": "Runtime",
  "description": "Sample Desc",
  "severity": 0,
  "business_component": "HR",
  "org_unit": "Unit 1",
  "technical_description": "Description"
}
```