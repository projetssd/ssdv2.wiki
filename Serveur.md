## Obtenir un serveur distant

* Vous aurez besoin d'un serveur dédié, disponible par exemple chez Hetzner, Kimsufi, OVH, Oneprovider, etc...

### Le script est actuellement compatible avec
* Ubuntu Server 16.04, 18.014 et 20.04
* Debian 9 et 10

Nous vous conseillons de ne pas utiliser de serveur VPS, vous n'aurez pas les performances suffisantes pour profiter pleinement du script.

Votre serveur doit être vierge, n'installez aucun élément c'est le script qui va le faire.

### Partitionnement

Si vous avez plusieurs disque durs sur le serveur, nous vous conseillons de passer en RAID pour utiliser tout l'espace disponible.
* Le serveur ne doit pas posséder de "/home" séparé au partitionnement.
* La partition accueillant les données devant être à la racine "/".
* Une partition pour le boot, d'une taille conseillée de 512Mo.
* Une partition pour le SWAP, d'une taille conseillée de 2048Mo.

### Root

Pour le moment l'installation doit être faite en tant que `root`. 
* pas de connexion user puis root ;)