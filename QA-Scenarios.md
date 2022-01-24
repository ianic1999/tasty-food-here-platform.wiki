|Test case|Issue #|Use case|Acceptance Criteria|Failure|
|:---:|:---:|---|---|---|
|1|5|Login into web page as ADMIN|Redirected to dashboard|Error/No redirection|
|2|5|Login with a wrong password|Validation message shown|No message shown/Successful login|
|3|12|Add new menu item from admin dashoboard|Menu item is added into db, image saved|Menu item not added/Image not saved|
|4|20|User registers in the system|Password is encrypted in DB|Password is raw|
|5|21|Run the server|There is a default ADMIN user in DB|No admin user in DB|