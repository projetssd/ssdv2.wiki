# Partager un compte google

Définition : il y a un "propriétaire" et un "locataire"
Le propriétaire doit déjà avoir un rclone configuré

Le propriétaire n'aura pas accès aux fichiers du locataire et vice-versa.

Le propriétaire peut supprimer les fichiers du locataire ou fermer son compte

# Méthode

Le propriétaire et le locataire doivent se synchroniser !

Le propriétaire doit envoyer une partie de son rclone.conf au locataire. Cette partie correspond à son drive non chiffré.

Par exemple
```
[seedbox_proprio]
client_id = xxxxxxxxxxxx-xxxxxxxxxxxx.apps.googleusercontent.com
client_secret = xxxxxxxxxxxxxxx
type = drive
scope = drive
token = {"access_token":"xxxx.xxxxxxxxxxxxxxxx","token_type":"Bearer","refresh_token":"1//0en0jLSWNB-xxxxxxxxxxxxxxxxxxxx","expiry":"2022-01-03T12:46:49.895145905+01:00"}
team_drive = xxxxxxxxx_AyyU0RUk9PVA
```

Le locataire rentre cette partie dans son propre rclone.conf, puis teste les accès, en faisant

```
rclone lsd seedbox_proprio
```

Normalement, l'accès doit être refusé.
Il faut lancer la commande

```
rclone config reconnect seedbox_proprio:
```
Et se laisser guider. Au moment de la question "use autoconfig", répondre "N". Le locataire doit alors donner l'url à propriétaire, qui doit accepter l'authorisation. Le propriétaire doit alors donner le code retour au locataire, qui va le rentrer dans la console.

Une fois fait, la commande 
```
rclone lsd seedbox_proprio
```
doit marcher.

## Création d'un répertoire

Le propriétaire doit créer un répertoire dans son google drive, via l'interface graphique. Supposons que ce répertoire soit appelé "locataire"

## création d'un remote pour le locataire

Le locataire doit créer un nouveau remonte sur son rclone, de type "crypt", et donc la source sera "seedbox:/locataire" (penser à adapter le nom !)
Le locataire choisit ses clés de chiffrement et ne les communique pas au propriétaire !

Dans notre exemple, le remote s'appelera seedbox_crypt

## prise en compte dans ssd

Sourcer l'environnement 
```
cd /opt/seedbox-compose 
source profile.sh
```
lancer la commande
```
manage_account_yml rclone.remote seedbox_crypt
```



