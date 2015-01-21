
# Instalación

### Actualizar el listado de los paquetes
    sudo apt-get update
### Actualizar los paquetes
    sudo apt-get upgrade
### Agregar llave pública de 'mpapis'
    gpg --keyserver hkp://keys.gnupg.net --recv-keys D39DC0E3
### Instalación de RVM, ruby y rails
    \curl -sSL https://get.rvm.io | bash -s stable --railss