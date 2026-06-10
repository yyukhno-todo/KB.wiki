
# How to install Odoo Instance for experiments

#### Pre-conditions
- Installed and configured Git
- Installed and configured Docker & Docker Compose
- Configured your prefer code editor (VS Code, Emacs, Vim, etc.)

### How to create your Odoo Development Environment

#### Step 1: Create work directory
You can use any method for creating a work directory everywhere you want


#### Step 2: Make configuration of docker containers

``` yaml
# The Vesion of the docker-compose notations
# I recommend version 3.8 for the ability to auto-creation all needed directory
version: '3.8'

# block of the containers
services:
    # The container with general identification `web` -- for operating Odoo App.
    web:
        # The Name of docker-image is `odoo:18`.  It is official image
        image: odoo:18
        # This key defined this container as dependent. 
        # This container will be started after the containers from the list
        depends_on:
            - db
        # The port mapping definitions:
        # Port 8069 in the container will be mapped to port 8070 on the host
        ports:
            - "8070:8069"
        # The volume mapping:
        # - `odoo-web-data` is an internal docker module.
        #       This module will be stored in docker's system folders,
        #       and will be saved and restored if this container is restarted
        # - `./config` -- the `config/` folder from your work directory will be
        #       mounted to the `/etc/odoo` directory inside the container
        # - `./addons` => `/mnt/extra-addons`
        volumes:
            - odoo-web-data:/var/lib/odoo
            - ./config:/etc/odoo
            - ./addons:/mnt/extra-addons

    db:
        hostname: db
        image: postgres:latest
        environment:
            - POSTGRES_DB=postgres
            - POSTGRES_PASSWORD=odoo
            - POSTGRES_USER=odoo
            - PGDATA=/var/lib/postgresql/data/pgdata
        volumes:
            - odoo-db-data:/var/lib/postgresql/data/pgdata

# block of the volumes used in containers
volumes:
    odoo-web-data:
    odoo-db-data:
```


> [!ATTENTION] Indents on the docker-compose.yml
> You must control indents level in this declarative file.
> Because it is an important part of yaml-syntax.

#### Step 3: First start of docker-compose

#### Step 4: Configure Git

_for example (Odoo 17 CE): [[How To Set Up Odoo17 With Docker On Windows]]_

_for example (Odoo 18 CE): [[Odoo 18 docker-compose]]_