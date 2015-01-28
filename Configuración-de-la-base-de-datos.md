### Configuración de la base de datos
    root@remote $ sudo su - postgres
    root@remote $ psql template1
    # Esto se escribe dentro de la consola de postgres interactiva
    CREATE DATABASE "db_name";
    CREATE USER db_user WITH PASSWORD 'password';
    GRANT ALL PRIVILEGES ON DATABASE "db_name" to db_user;
    exit
