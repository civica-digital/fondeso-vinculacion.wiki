https://gorails.com/deploy/ubuntu/14.04
### ¿Qué es fondeso vinculación?

### Actualizar el listado de los paquetes
    sudo apt-get update
### Actualizar los paquetes
    sudo apt-get upgrade
### Agregar llave pública de 'mpapis'
    gpg --keyserver hkp://keys.gnupg.net --recv-keys D39DC0E3
### Instalación de RVM, ruby y rails
    \curl -sSL https://get.rvm.io | bash -s stable --railss
### Instalación nodejs
    sudo add-apt-repository ppa:chris-lea/node.js
    sudo apt-get install nodejs
### Postgresql
    sudo apt-get install postgresql postgresql-contrib libpq-dev
### Setup de usuario
    sudo su - postgres
    psql template1
    CREATE DATABASE "db_name";
    CREATE USER user_name WITH PASSWORD 'password';
    GRANT ALL PRIVILEGES ON DATABASE "db_name" to user_name;
    exit
### 