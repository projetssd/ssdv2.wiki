## Valable uniquement si vous n'utilisez pas le script automatique intégré dans SSD
#### Mise à jour de rclone `sudo rclone selfupdate`

#### Rclone est un "rsync pour le cloud". Il est utilisé pour transférer des données vers ou à partir de divers fournisseurs de stockage en ligne comme par exemple Google Drive.

> Le guide ci-dessous suppose que vous utilisez Google Drive.

## 1er Étape : Création fichier rclone.config

> vous aurez besoin de l'id client et du code secret du client - de votre projet `drive`

- connectez vous à l'adresse suivante [Projet Drive](https://console.developers.google.com/)
- sur le côté gauche, cliquer sur `identifiant`
- puis cliquer sur le crayon (placé à droite de la colonne id client)
- dans la nouvelle fenêtre vous aurez accès à l'id client et au mot de passe
   
***
##### Connectez vous à votre serveur en ssh

- depuis votre shell, taper `rclone config` puis entrer
- Taper n for "New remote" puis Enter  

![](https://camo.githubusercontent.com/f2a2b49e79a564c578562da99b6b61097448d850/68747470733a2f2f692e696d6775722e636f6d2f76595a6e3953622e706e67)  

- Pour "name", Taper google par exemple  

![](https://camo.githubusercontent.com/5adcee7d0845b5c309444c7dc6eb922e85b38023/68747470733a2f2f692e696d6775722e636f6d2f374e39374547612e706e67)  

- Pour Type of storage, taper le chiffre correspondant au drive  

![](https://camo.githubusercontent.com/f98ce56d91e6d01b55adb954200e9d544f5fa44f/68747470733a2f2f692e696d6775722e636f6d2f435075577435752e706e67)   

- Pour "Google Application Client ID", `coller le Client ID` correspondant à votre projet 'drive' et appuyer sur Enter.   disponible ici [Dashboard API](https://console.developers.google.com)

<img width="1129" alt="identifiant et mot de passe" src="https://user-images.githubusercontent.com/64525827/95494655-86717f80-099e-11eb-8f1b-82bdb914a904.png">


![](https://camo.githubusercontent.com/171288697d8b609946004b2cae9221e6b29d825e/68747470733a2f2f692e696d6775722e636f6d2f353964485a71622e706e67)  

- Pour "Google Application Client Secret", `coller le Client Secret` et appuyer sur Enter.  

![](https://camo.githubusercontent.com/c31f719f9242ceaba621dcd7e52cb75ab01e6fa7/68747470733a2f2f692e696d6775722e636f6d2f5371537361387a2e706e67)  

- Appuyer sur Enter  

![](https://camo.githubusercontent.com/8310627d8274f7303adef9054d550c6e52ffd9be/68747470733a2f2f692e696d6775722e636f6d2f50366f33634e7a2e706e67)  

- Pour "ID du dossier racine", laissez vide et appuyez sur Entrée  

![](https://camo.githubusercontent.com/e45bc87329056928f1082c82068170de9e192261/68747470733a2f2f692e696d6775722e636f6d2f4264736236424d2e706e67)  

- Pour "Chemin du fichier JSON des informations d'identification du compte de service", laissez ce champ vide et appuyez sur Entrée  

![](https://camo.githubusercontent.com/6c8a886b12baefb7402a9c0809f27fda366c501a/68747470733a2f2f692e696d6775722e636f6d2f656158756d4e4a2e706e67)  

- Pour "Edit advanced config", taper n appuyer sur Entrée  

![](https://camo.githubusercontent.com/bd5710eb5e1f820fef07f5dc8fbc682dd314601c/68747470733a2f2f692e696d6775722e636f6d2f6b78483678314e2e706e67)  

- Pour "Utiliser la configuration automatique?", Tapez n puis appuyer sur Entrée  

![](https://camo.githubusercontent.com/dfbb07f67780367b99dba9fb8fb46509dd973c8e/68747470733a2f2f692e696d6775722e636f6d2f456259445754542e706e67)  

- Dans la section suivante, copiez le lien indiqué et ouvrez-le dans le navigateur de votre ordinateur hôte  

![](https://camo.githubusercontent.com/8a4e39433150c364c4533597004fcda342370928/68747470733a2f2f692e696d6775722e636f6d2f6f4c30445150762e706e67)  

- Si vous êtes invité à vous connecter, utilisez le compte Google Drive sur lequel vous souhaitez stocker vos données  

![](https://camo.githubusercontent.com/9e04180439468c1462f544d23ccf788160af9230/68747470733a2f2f692e696d6775722e636f6d2f665472666e54442e706e67)  

- Donner l'accès en cliquant sur "Autoriser  

![](https://camo.githubusercontent.com/7d4a36df047fd323f0e72f8b127ea715e50eb5bc/68747470733a2f2f692e696d6775722e636f6d2f5343597146674c2e706e67)  

- Vous devez recevoir un "code de vérification". Copiez le.  

![](https://camo.githubusercontent.com/6ec3405c7880bce129930755f14bc7dc2cc0e1bc/68747470733a2f2f692e696d6775722e636f6d2f7761556236717a2e706e67)  

- Collez le "code de vérification" à l'invite de commande et appuyez sur Entrée  

![](https://camo.githubusercontent.com/9735e23e3b6b6af4e5d999b62a78788d59961ff9/68747470733a2f2f692e696d6775722e636f6d2f393763514f4f762e706e67)  

- Taper y puis Entrée  

![](https://raw.githubusercontent.com/kesurof/ssd/master/images/teamdrive.png)  

- Sélectionner votre Dossier partagés précédemment créé
```
Fetching team drive list...
Choose a number from below, or type in your own value
 1 / sharedrive
   \ "0AP2LyUXXXXk9PVA"
Enter a Team Drive ID> 1
```

- Taper y puis Entrée

![](https://camo.githubusercontent.com/9bb5a8891fc5b9a946937913d1aea2f9df3e46ef/68747470733a2f2f692e696d6775722e636f6d2f6967704e444b622e706e67) 

- Pour quitter, tapez q et appuyez sur Entrée  

![](https://camo.githubusercontent.com/803694ac4a3eb905625c6138b05ac1b5ff1b5098/68747470733a2f2f692e696d6775722e636f6d2f68396c6251446e2e706e67)