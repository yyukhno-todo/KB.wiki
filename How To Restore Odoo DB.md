
## Restore database from zip file

1. Go to database manager page
2. Click "Restore database" button
3. Fill master password
4. Upload zip file
5. Fill database name
6. Click "This database is a copy" check box
7. Click "Continue" button
8. Waiting for restoring data base

![](../Assets/Images/Restore1.jpg)
![](../Assets/Images/Restore1a.jpg)
![](../Assets/Images/Restore2.jpg)
![](../Assets/Images/Restore3.jpg)

---
## Restore database from dump.sql file

1. Open power shell
2. Start docker
3. Input next commands:
	- to execute command for database creating in the container with Odoo DB
	  ```
		docker exec -it odoo-db-1 createdb -U odoo advantis_backup
		```
		- `odoo-db-1` - the name of the container with odoo database
		-  `createdb` - the name of postgres toolkit utility for new database creation
		-  `-U odoo` - specified the name of postgres db user
		-  `advantis_backup` - the name of the odoo database

	- to apply SQL-dump instruction for this Odoo DB
	  ```
			cat .\dump.sql | docker exec -i odoo-db-1 psql -U odoo -d advantis_backup
		```
		- `cat .\dump.sql` - Select the file you want to run. It is important that this file is in the docker container folder.
		- ` | ` - This sign starts reading our sql file and executing each line in it, as if manually.
4. Waiting for restoring data base
