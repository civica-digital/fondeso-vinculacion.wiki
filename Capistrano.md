Para que la instalación funcione correctamente tendremos que reemplazar algunas líneas del código en nuestro archivo.

### config/deploy.rb

Ubicar las siguentes líneas: 

    set :deploy_to, '/home/deploy/public_html/#{fetch(:application)}'
    set :tmp_dir, "/home/deploy/tmp"

Y sustituir por:

    set :deploy_to, '/home/username/public_html/#{fetch(:application)}'
    set :tmp_dir, "/home/username/tmp"

### config/deploy/production.rb

Todo el contenido en este archivo debe de ser sustituido por:

    server 'direccion_ip_del_servidor', roles: %w{web app db}
    set :ssh_options, user: 'username', port: puerto_ssh_del_servidor

Después probaremos que no exista ningún problema

    bundle exec cap production deploy:check:directories deploy:check:linked_dirs deploy:check:make_linked_dirs

Este comando nos creará una carpeta '~/public_html'. Manualmente tenemos que **crear** algunos archivos que por cuestiones de seguridad no se encuentran en el repositorio.

### database.yml

Creamos el archivo en ~/public_html/emprendecdmx_webapp/shared/config/database.yml y añadimos el siguiente contenido:

    default: &default
    adapter: postgresql
    pool: 5
    timeout: 5000
    host: localhost
    username: db_name
    password: password

    development:
      <<: *default
      database: fondeso

    test: &test
      <<: *default
      database: test

    production:
      <<: *default
      database: emprende_cdmx_db

    cucumber:
      <<: *test

### secrets.yml

Creamos el archivo en ~/public_html/emprendecdmx_webapp/shared/config/secrets.yml y añadimos el siguiente contenido:

    production:
      secret_key_base: <%= ENV["EMPRENDECDMX_WEBAPP_PRODUCTION_SECRET_KEY_BASE"] %>

### nginx.conf

Creamos el archivo en ~/public_html/emprendecdmx_webapp/shared/config/nginx.conf y añadimos el siguiente contenido:

    upstream puma {
      server unix:///home/username/public_html/emprendecdmx_webapp/shared/tmp/sockets/emprendecdmx_webapp-puma.sock;
    }

    server {
      listen 80 default_server deferred;
      # server_name example.com;

      root /home/username/public_html/emprendecdmx_webapp/current/public;
      access_log /home/username/public_html/emprendecdmx_webapp/current/log/nginx.access.log;
      error_log /home/username/public_html/emprendecdmx_webapp/current/log/nginx.error.log info;

      location ^~ /assets/ {
        gzip_static on;
        expires max;
        add_header Cache-Control public;
      }

      try_files $uri/index.html $uri @puma;
      location @puma {
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header Host $http_host;
        proxy_redirect off;

        proxy_pass http://puma;
      }

      error_page 500 502 503 504 /500.html;
      client_max_body_size 10M;
      keepalive_timeout 10;
    }

### .env

Creamos el archivo en ~/public_html/emprendecdmx_webapp/shared/.env y añadimos y reemplazamos el siguiente contenido por el nuestro:

    EMPRENDECDMX_WEBAPP_PRODUCTION_SECRET_KEY_BASE: 18624e60895a84b3eaa2654af4c65ded0d8fe2d1752ad1363baf58b9e84a7222a480541dfc53db77c86aa02d4a2dadb87ae0bba9f806b48db6397f99cb8d9331
    ACTION_MAILER_HOST:         dominio.sitio.com
    APP_NAME:                   Emprende CDMX
    LANG:                       en_US.UTF-8
    MAILER_ADDRESS_FONDESO:     dudasemprendecdmx@fondeso.df.gob.mx
    MAILER_DEFAULT_FROM:        Fondeso <dudasemprendecdmx@fondeso.df.gob.mx>
    SMTP_CONFIG_ADDRESS:        smtp.sendgrid.net
    SMTP_CONFIG_DOMAIN:         config_domain.com
    SMTP_CONFIG_PASSWORD:       replace_for_a_password
    SMTP_CONFIG_USERNAME:       username@site.com

### Nginx
    sudo rm /etc/nginx/sites-enabled/default
    sudo ln -nfs /home/username/public_html/emprendecdmx_webapp/current/config/nginx.conf /etc/nginx/sites-enabled/appname
    sudo service nginx start

### Deploy

    bundle exec cap production deploy