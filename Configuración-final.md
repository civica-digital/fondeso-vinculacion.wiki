### Configuración final

Al reiniciar el servidor tendrás que iniciar puma de manera manual con el siguiente comando:

    me@localhost $ bundle exec cap production deploy:restart

Para configurar este servicio y que se inicie automáticamente en el servidor. Deberás modificar el archivo /etc/rc.local y agregar la siguiente línea:

    # Se abre el editor
    #!/bin/sh -e
    .
    .
    .
    cd /home/emprende_webapp/public_html/emprendecdmx_webapp/current && ( RACK_ENV=production /usr/local/rvm/bin/rvm 2.1.3 do bundle exec puma -C /home/emprende_webapp/public_html/emprendecdmx_webapp/shared/puma.rb --daemon )
    exit 0