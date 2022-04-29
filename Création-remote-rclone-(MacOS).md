## Création des remotes pour utiliser le stockage Google sur votre serveur.  

> ce guide est uniquement pour MacOS (autres version : Windows, Linux)  

#### pré-requis 👍🏻 
1. Installation de Homebrew
2. Installation de rclone
3. Création d'un projet API Google drive (disponible [ici](https://github.com/projetssd/ssdv2/wiki/Cr%C3%A9ation-API-Google))
4. Un navigateur en session privée connecté sur votre compte Google (celui avec le projet API Google)


### Installation de Homebrew

Rendez vous sur la page de [Homebrew](https://brew.sh/index_fr) pour copier/coller la commande d'installation  

<img width="821" alt="brew" src="https://user-images.githubusercontent.com/64525827/165914239-8aa4b0c1-2f84-4c41-b741-f8cfc55206e3.png">

### Installation de rclone

`brew install rclone`

## Pour la suite, vous devez avoir réalisé les étapes 3 et 4

### création du premier remote Gdrive

##### Connectez vous à votre serveur en ssh

- depuis votre shell, taper `rclone config` puis entrer
- Taper n for "New remote" puis Enter  

![](https://camo.githubusercontent.com/f2a2b49e79a564c578562da99b6b61097448d850/68747470733a2f2f692e696d6775722e636f6d2f76595a6e3953622e706e67)  

- Pour "name", Taper google par exemple  

![](https://camo.githubusercontent.com/5adcee7d0845b5c309444c7dc6eb922e85b38023/68747470733a2f2f692e696d6775722e636f6d2f374e39374547612e706e67)  

- Pour Type of storage, taper le chiffre correspondant à Google Drive \ (drive) 

![](https://camo.githubusercontent.com/f98ce56d91e6d01b55adb954200e9d544f5fa44f/68747470733a2f2f692e696d6775722e636f6d2f435075577435752e706e67)   

- Pour "Google Application Client ID", `coller le Client ID` correspondant à votre projet 'drive' et appuyer sur Enter.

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

- Pour "Utiliser la configuration automatique?", Tapez y puis appuyer sur Entrée  

<img width="1081" alt="autoconfig" src="https://user-images.githubusercontent.com/64525827/165916281-69016e9d-835f-4032-8323-4fe2817ed34f.png">

- Copier la ligne **http://127.0.0.1:53682/auth?state=0vK_dA1aQDIOIryBIIGYaw** et coller dans votre session privée.  

![Quickstart](https://user-images.githubusercontent.com/64525827/165916532-55dbf3f8-b23b-442c-a440-32fab590bf8f.png)

- cliquer sur **autoriser** puis retourner sur votre shell  

- Pour "Configure this as a Shared Drive (Team Drive)?", taper y appuyer sur Entrée  

<img width="463" alt="teamdrive" src="https://user-images.githubusercontent.com/64525827/165917258-092af5a8-bd1e-4e0e-8706-e109bee3603f.png">

- Pour "Choose a number from below", taper le numéro correspondant à votre stockage puis Entrée  



