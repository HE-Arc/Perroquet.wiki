# Déploiement automatique avec capistrano
Voir les fichiers suivants:
* config/deploy.rb
* config/deploy/production.rb

Étapes:
1. Copie des fichiers
2. Installation/mise à jour du venv
3. Application des migrations
4. Collect des fichiers static
5. Redémarrage du serveur uwsgi
6. Installation des dépendances vuejs
7. Compilation du frontend

# Github action
Voir les fichiers suivants:
* .github/workflows/deploy.yml
* .github/workflows/quality.yml

1. Vérification de qualité avec sonarqube [master]
2. Déploiement capristano [master]

# Configuration du serveur
Ajout des variables d'environnement dans `/etc/container_environment/`

configuration nginx:
```
# Nginx configuration
# -------------------
# vim: set ft=nginx:
#

map $http_upgrade $connection_upgrade {
    default Upgrade;
    ''      close;
}

upstream uwsgi {
    server unix:/tmp/uwsgi.sock fail_timeout=0;
}


server {
    listen 80;
    server_name _;

    client_max_body_size 4G;

    root /var/www/Perroquet/current/frontend/dist;

    access_log /var/www/logs/access.log;
    error_log /var/www/logs/error.log;

    index index.html index.htm;

    location / {
	try_files $uri $uri/ /index.html;        
#alias /var/www/Perroquet/current/frontend/dist/; # your Django project's static files - amend as required
    }

    location /static {
        alias /var/www/Perroquet/current/backend/static/; # your Django project's static files - amend as required
    }

    location /media {
	alias /var/www/Perroquet/current/backend/media/;
    }

    # WebSocket
    location /backend/ws {
        proxy_pass http://uwsgi;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header Host $http_host;
        proxy_redirect off;

        # WebSocket proxy.
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection $http_connection;
    }

    location /backend/ {
        try_files $uri @wsgi;
    }

    location @wsgi {
        uwsgi_pass uwsgi;
        include uwsgi_params;
    }
}
```

Configuration uwsgi:
```
[uwsgi]
plugin=python3

; Socket must be writable by nginx.
socket=/tmp/uwsgi.sock
chmod-socket=777
uid=www-data
gid=www-data

; Environment variables from the container.
envdir=/etc/container_environment
; Application should exist within a virtualenv.
chdir=/var/www/Perroquet/current/backend
virtualenv=/var/www/Perroquet/shared/env/
module=PerroquetProject.wsgi:application

; Logging
logto=/var/www/logs/uwsgi.log
```

# Correction d'une erreur ssl avec la bdd mysql
dans le fichier `/usr/lib/ssl/openssl.cnf` ajouter:

```
openssl_conf = default_conf

----reste du fichier----

[ default_conf ]

ssl_conf = ssl_sect

[ssl_sect]

system_default = ssl_default_sect

[ssl_default_sect]
MinProtocol = TLSv1
CipherString = DEFAULT:@SECLEVEL=1
```