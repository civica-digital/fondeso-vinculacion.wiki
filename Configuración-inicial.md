### Preinstalación
    user@remote: Se refiere a un usuario en el servidor dónde ocurrirá la instalación
    root@remote: Permisos de 'root' en el servidor remote.
    me@localhost: Mi usuario en mi máquina local.
### Configuración inicial
    user@remote $ sudo apt-get update
    user@remote $ sudo apt-get upgrade
    user@remote $ sudo gpg --keyserver hkp://keys.gnupg.net --recv-keys D39DC0E3
    user@remote $ sudo apt-get update
    user@remote $ sudo apt-get install curl git-core nginx -y

### Autenticación
Por cuestiones de seguridad debemos de crear un usuario que no tenga permisos de administrador.

    root@remote $ sudo adduser username
    root@remote $ sudo passwd -l username

La primera línea crea a un usuario estándar, mientras que la segunda crea una contraseña que no es posible escribir para que no se pueda entrar a través de este método. **Queremos poder conectarnos con llaves de ssh al usuario desde nuestros dispositivos al servidor**.

La llave la puedes crear de la siguiente forma:

    me@localhost $ ssh-keygen -t rsa -C 'usuario@correo_electrónico.com'

Nos va a pedir que escribamos una contraseña (passphrase). Es una medida de seguridad en caso de que nuestro dispositivo sea robado, no puedan utilizar las llaves. **No la olvides.**

Ahora necesitamos copiar nuestra llave en el servidor el siguiente comando es un ejemplo de como obtener nuestra llave:

    me@localhost $ cat ~/.ssh/id_rsa.pub
    ssh-rsa jccXJ/JRfGxnkh/8iL........dbfCH/9cDiKa0Dw8XGAo01mU/w==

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
    user@remote $ sudo add-apt-repository ppa:chris-lea/node.js
    user@remote $ sudo apt-get update
    user@remote $ sudo apt-get install nodejs

    user@remote $ sudo apt-get install postgresql postgresql-contrib libpq-dev

### Instalación de RVM, ruby y rails
    root@remote $ gpg --keyserver hkp://keys.gnupg.net --recv-keys 409B6B1796C275462A1703113804BB82D39DC0E3
    root@remote $ \curl -sSL https://get.rvm.io | bash -s stable --rails