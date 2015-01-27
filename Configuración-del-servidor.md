### Configuración inicial
    root@remote $ sudo apt-get update
    root@remote $ sudo apt-get upgrade
    root@remote $ gpg --keyserver hkp://keys.gnupg.net --recv-keys D39DC0E3
    root@remote $ sudo apt-get install curl git-core nginx -y

### Autenticación
Por cuestiones de seguridad debemos de crear un usuario que no tenga permisos de administrador.

    root@remote $ adduser username
    root@remote $ passwd -l username

La primera línea crea a un usuario estándar, mientras que la segunda crea una contraseña que no es posible escribir para que no se pueda entrar a través de este método. **Queremos poder conectarnos con llaves de ssh al usuario desde nuestros dispositivos al servidor**.

La llave la puedes crear de la siguiente forma:

    me@localhost $ ssh-keygen -t rsa -C 'usuario@correo_electrónico.com'

Nos va a pedir que escribamos una contraseña (passphrase). Es una medida de seguridad en caso de que nuestro dispositivo sea robado, no puedan utilizar las llaves. **No la olvides.**

Ahora necesitamos copiar nuestra llave en el servidor el siguiente comando es un ejemplo de como obtener nuestra llave:

    me@localhost $ ssh-add -L
    ssh-rsa jccXJ/JRfGxnkh/8iL........dbfCH/9cDiKa0Dw8XGAo01mU/w== /Users/me/.ssh/id_rsa

Y en el servidor haremos lo siguiente:

    me@localhost $ ssh root@remote
    root@remote $ su - username
    username@remote $ cd ~
    username@remote $ mkdir .ssh
    username@remote $ echo "ssh-rsa jccXJ/JRfGxnkh/8iL........dbfCH/9cDiKa0Dw8XGAo01mU/w==        /Users/me/.ssh/id_rsa" >> .ssh/authorized_keys
    username@remote $ chmod 700 .ssh
    username@remote $ chmod 600 .ssh/authorized_keys

Si hicimos las cosas correctamente podemos hacer algo como se muestra a continuación sin necesidad de que el servidor nos solicite una contraseña:

    me@localhost $ ssh username@one-of-my-servers.com 'hostname; uptime'
    one-of-my-servers.com
    19:23:32 up 62 days, 44 min, 1 user, load average: 0.00, 0.01, 0.05

### Instalación de nodejs y postgresql
    root@remote $ sudo add-apt-repository ppa:chris-lea/node.js
    root@remote $ sudo apt-get update
    root@remote $ sudo apt-get install nodejs

    root@remote $ sudo apt-get install postgresql postgresql-contrib libpq-dev

### Configuración de la base de datos
    root@remote $ sudo su - postgres
    root@remote $ psql template1
    # Esto se escribe dentro de la consola de postgres interactiva
    CREATE DATABASE "db_name";
    CREATE USER username WITH PASSWORD 'password';
    GRANT ALL PRIVILEGES ON DATABASE "db_name" to username;
    exit

### Instalación de RVM, ruby y rails
    me@localhost $ \curl -sSL https://get.rvm.io | bash -s stable --rails