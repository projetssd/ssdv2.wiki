## Réglages Qbittorrent

Par défaut il faut utiliser comme identifant (admin/adminadmin)

### Chemin d'enregistrement des fichiers

source des données : /home/USER/local/qbittorrent/downloads/...

!! ATTENTION !!
Si vous utilisez un chemin spécifique (par exemple /home/user/local/qbittorrent), il faut penser à modifier la configuration de cloudplow/crop pour que le dossier ne soit pas pris en compte pour les uploads

> Depuis l'interface, il faut il faut utiliser le chemin complet `/home/USER/local/qbittorrent/downloads/...`  

On va commencer par sécuriser et mettre en Français l'interface 

#### Language   (Outils/Option/interface web)
![francais](https://user-images.githubusercontent.com/64525827/107520001-33f4d980-6bb1-11eb-8690-249c3723710c.png)

On peut changer ici le nom d'utilisateur et le mot de passe par défaut
#### Authentification   (Outils/Option/interface web)
![auth](https://user-images.githubusercontent.com/64525827/107520003-348d7000-6bb1-11eb-9693-c6499659648d.png)


#### Téléchargement   (Outils/Option/Téléchargements)
![enregistrement](https://user-images.githubusercontent.com/64525827/107518518-63a2e200-6baf-11eb-828b-2891a6c16588.png)


## Optimisations   


#### Gestion du cache   (Outils/Option/Avancé/Section libtorrent)
il faut désactiver l'utilisation du cache 

![cache](https://user-images.githubusercontent.com/64525827/107519416-8aade380-6bb0-11eb-82bb-15065cacc821.png)


#### Connexions  (Outils/Option/Connexion)   
![connexions](https://user-images.githubusercontent.com/64525827/107518883-d2803b00-6baf-11eb-97da-bc94d2bc2baf.png)


#### Priorisation   (Outils/Option/BitTorrent)   

![priorisation](https://user-images.githubusercontent.com/64525827/107518996-f774ae00-6baf-11eb-9a90-31e456974b22.png)

