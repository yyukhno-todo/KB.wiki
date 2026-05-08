## 1. Create a Working Directory

Open **PowerShell** and run:

``` shell
cd $HOME\Desktop
mkdir (directory_name)
cd (directory_name)
```

## 2. Create `docker-compose.yml`
Inside created directory **directory_name**, create a **docker-compose.yml** file:
``` shell
New-Item -Path . -Name "docker-compose.yml" -ItemType "file"
```

Open it with Notepad or VS Code:
``` shell
notepad.exe docker-compose.yml
```

Copy and paste the following content:
``` yaml
version: '3.8'

services:
  odoo:
    image: odoo:17
    container_name: odoo17
    depends_on:
      - db
    ports:
      - "8069:8069"
    volumes:
      - odoo_data:/var/lib/odoo
      - ./addons:/mnt/extra-addons
    environment:
      - HOST=db
      - USER=odoo
      - PASSWORD=odoo

  db:
    image: postgres:latest
    container_name: odoo17_db
    environment:
      POSTGRES_DB: postgres
      POSTGRES_USER: odoo
      POSTGRES_PASSWORD: odoo
    volumes:
      - postgres_data:/var/lib/postgresql/data

volumes:
  odoo_data:
  postgres_data:
```

Save and close the file.

## 3. Start Docker Containers
Run the following command to start Odoo and PostgreSQL:
`docker-compose up -d`

Wait for the containers to start.

## 4. Check Running Containers

To verify the containers are running, execute:
`docker ps`

You should see two containers (main and db).

## 5. Open Odoo in Browser 

Go to **[http://localhost:8069](http://localhost:8069)** in your browser. You should see the **Odoo database setup page**.

Set up the **Odoo database (database name, email, password)** and then click the **"Create Database"** button.

Wait for creating database. After it creation the Odoo login page will be displayed. Input entered while database creation credentials (**email, password**), then click the login button.

**Congratulations! Odoo 17 is now running locally on Docker!**

## 6. Stop Containers

To stop the containers, run:
```
docker-compose down
```







