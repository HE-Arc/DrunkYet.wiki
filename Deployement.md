Déploiement
===========

Récupération de l'application
-----------------------------

Pour le déploiement de l'application sur le serveur, nous avons, d'abord, cloné le git dans le dossier `~\www\app\` du serveur avec la commande suivante (à exécuter dans le dossier)

```Bash
git clone https://github.com/HE-Arc/DrunkYet.git .
```

Puis, nous avons installer les paquets PHP avec composer.
```Bash
composer install
```

Ensuite, il à fallut donner les droits d'accès aux dossiers.
```Bash
sudo setfacl -dR -m g:poweruser:rwx storage bootstrap/cache
sudo setfacl -R -m u:www-data:rwx storage bootstrap/cache
```

Ensuite il faut créer le fichier `.env` (voir section dédiée) et lui mettre les informations de connexion vers la base de données.

La base de données sera créera ensuite avec une simple

```
php artisan migrate:fresh
```

Configuration de Nginx
----------------------

Une fois l'application mise sur le serveur, il faut configurer Nginx pour l'utiliser comme racine.
Pour ce faire, nous devant modifier le fichier `~/www/config/nginx.conf` comme suit:
```
server {
    ...
    root /var/www/app/DrunkYet/public;
    ...
```

Fichier `.env`
-------------

Le fichier `.env` contient la configuration de l'application Laravel. Il a été modifié pour correspondre à nos besoins.

### Configuration de l'application

Ces lignes permettent de définir le nom, l'url, le "mode" de l'application.

```
APP_NAME=DrunkYet
APP_ENV=production
APP_KEY=base64:smfBM/g2AdmI7FLIcgcJNBeM2tra744Y2mtSp08GnJI=
APP_DEBUG=true
APP_LOG_LEVEL=debug
APP_URL=https://drunkyet.srvz-webapp.he-arc.ch
```

### Configuration de la base de données

Ces lignes configure l'accès à la base de données. Nous avons décider d'entrer les informations de connexion dans ce fichier car il est protégé (car pas envoyé par git). Dans le cas des serveurs de l'école, les bases de données n'étant accessible avec cette adresse que en local cette sécurité n'est pas forcément nécessaire.
```
DB_CONNECTION=mysql
DB_HOST=mysql
DB_PORT=3306
DB_DATABASE=drunkyet
DB_USERNAME=drunkyet
DB_PASSWORD=svraygYrOlnz
```

### Configuration du serveur mail

Ces lignes permettent de configurer l'accès aux serveur SMTP. Dans le cas de l'école, il s'agit d'un mailtrap disponible à l'adresse suivante https://webmail.srvz-webapp.he-arc.ch.

```
MAIL_DRIVER=smtp
MAIL_HOST=smtp
MAIL_PORT=1025
MAIL_USERNAME=null
MAIL_PASSWORD=null
MAIL_ADDRESS=noreply@example.org
MAIL_NAME="No Reply"
MAIL_ENCRYPTION=null
```

### Autres lignes

Les autres lignes configurent le serveur PHP.

```
BROADCAST_DRIVER=log
CACHE_DRIVER=file
SESSION_DRIVER=file
SESSION_LIFETIME=120
QUEUE_DRIVER=sync

REDIS_HOST=127.0.0.1
REDIS_PASSWORD=null
REDIS_PORT=6379

PUSHER_APP_ID=
PUSHER_APP_KEY=
PUSHER_APP_SECRET=
```

Mise à jours de l'application
----------------------------

Avec cette configuration, il est facile de mettre à jour l'application. Pour mettre à jour, il suffit de lancer la commande suivante (depuis les dossier `~/www/app/`): 
```
git pull
```

De manières à rendre cette commande encore moins rébarbative, nous avons créé un script `~/deploy.sh` dont le contenu est le suivant : 
```Bash
#!/bin/sh

cd ~/www/app
git pull

```

De manière à être encore plus rapide, nous avons créer un alias pour ce script. Cet alias à été ajouté au fichier `~/.bash_profile`.
```Bash
alias deploy="bash $HOME/deploy.sh"
```

Grâce à ça, on n'as plus qu'a lancer la commande `deploy` pour déployer une nouvelle version.