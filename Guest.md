# Gestion des utilisateurs invités
## Création d'un utilisateur à la volée
Chaque utilisateur ayant ses propres consommations pour le calcul d’alcoolémie, à chaque fois qu'un utilisateur presse sur le bouton "continuer comme invité" nous créons un invité à la volée. Sachant que l'adresse e-mail est notée comme unique dans la base de données, on utilise l'id du dernier utilisateur + 1 qu'on concatène à l'adresse mail pour obtenir une adresse unique. Pour ce qui est du poids, il est calculé comme étant une moyenne du poids de tous les utilisateurs du site et le genre est défini comme étant masculin.
## Nettoyage de la base de données
### Création de la commande
Le problème de l'ajout d'utilisateurs à la volée est que la base de donnée commence vite à être remplie d'utilisateurs inutiles. Pour palier à ce problème, nous avons créé une commande appelée DestroyGuest qui peut être lancée depuis la ligne de commande de la manière suivante:
```
  php artisan destroy:guest
```
Cette commande détruit tous les invités vieux de plus de 24 heures.
### Scheduling du nettoyage
Une fois la commande créée, nous l'avons ajouté dans la fonction schedule du fichier `app/Console/Kernel.php` de la manière suivante `$schedule->command('destroy:guest')->daily('09:00');` ce qui définit que la commande doit être exécutée tous les jours à 9h. Finalement, nous avons ajouté un cronjob sur le serveur pour que la commande soit exécutée de manière récurrente. Nous avons donc ajouté cette ligne: 
```
 * * * * * php chemin/vers/artisan schedule:run 1>> /dev/null 2>&1
``` 
Dans le fichier ouvert avec `crontab -e` ce qui va lancer la commande `schedule:run` à chaque minute de la journée pour tester si la commande `destroy:guest` doit être lancée à ce moment (9h) et si c'est le cas il exécute la commande.