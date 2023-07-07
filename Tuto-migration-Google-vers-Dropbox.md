# Tuto migration Google vers Dropbox

***

> Attention cela concerne ma propre migration, il peut y avoir des divergences pour vous. N'hésitez pas à demander de l'aide sur le discord

***


## Mise à jour de Rclone, il faut au minimum la version 1.58

- `rclone version` pour connaitre votre version actuelle
- `rclone selfupdate` pour mettre à jour vers la dernière version dispo

> à partir de 1.62.2, il faut installer fuse3 `sudo apt install fuse3`

## Dropbox :

Vous devez ajouter un dossier nommé “Medias” à la racine de Dropbox

### Création du remote Dropbox :

- création de dropbox non crypté : ne pas rentrer d'id ni de password pour générer le token
- création de dropbox crypté : penser à voir dans les options pour 3 (Encode using base32768) voir l’exemple plus bas

### Ajout du remote dropbox dans le rclone.config du serveur : (ça doit ressembler à ce qui est ci-dessous)

```jsx
[dropbox]
type = dropbox
token = {"access_token":"sl.BgNdT0uK1-fq","token_type":"bearer","refresh_token":"sN4vbcqQXsclGm6","expiry":"2023-06-1302:00"}

[dropbox_crypt]
type = crypt
filename_encoding = base32768
suffix = none
remote = dropbox:Medias
password = ******************
password2 = ******************

[teamdrive]
type = drive
client_id = ******************-8h5ontent.com
client_secret = ******************
scope = drive
token = {"access_token":"ya29.a0AW0169","token_type":"Bearer","refresh_token":"1//03ECegslU4M","expiry":"202302:00"}
team_drive = ******************
root_folder_id = 

[teamdrive_crypt]
type = crypt
remote = teamdrive:Medias
filename_encryption = standard
password = ******************
password2 = ******************
```

### Ajout du service rclone-dropbox et ajout du point de montage dans Mergerfs :

```jsx
nano /etc/systemd/system/rclone-dropbox.service
```

Remplacer $USER, $GROUP, $uid et $gid par vos paramètres.

```jsx
[Unit]
Description=Dropbox Rclone VFS Mount
AssertPathIsDirectory=/mnt/dropbox
Wants=network-online.target
After=network-online.target

[Service]
User=$USER
Group=$GROUP
Type=notify
Environment=RCLONE_CONFIG=/home/$USER/.config/rclone/rclone.conf
TimeoutStopSec=60
ExecStartPre=/bin/sleep 10
ExecStart=/usr/bin/rclone mount \
  --allow-other -v \
  --async-read=true \
  --allow-non-empty \
  --buffer-size=32M \
  --poll-interval=15s \
  --size-only \
# change for your media user/group 
  --uid=$uid--gid=$gid\
  --umask=002 \
  --rc \
  --rc-no-auth \
  --rc-addr=localhost:5729 \
  --dir-cache-time=5000h \
  --log-systemd \
  --user-agent='Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/74.0.3729.131 Safari/537.36' \
  --cache-dir=/home/$USER/.config/rclone/cache \
  --use-mmap \
  --vfs-read-ahead=128M \
  --vfs-read-chunk-size=32M \
  --vfs-read-chunk-size-limit=2G \
  --vfs-cache-max-age=504h \
  --vfs-cache-mode=full \
  --vfs-cache-poll-interval=30s \
  --vfs-cache-max-size=250G \
  --disable-http2 \
  --tpslimit 12 \
  --tpslimit-burst 0 \
# limit bw to 50 Mib/s 
  --bwlimit-file 50M \
  dropbox_crypt: /mnt/rclone/
ExecStartPost=/usr/bin/rclone rc vfs/refresh recursive=true --url http://localhost:5729 _async=true
ExecStop=/bin/fusermount -uz /mnt/rclone
Restart=on-abort
RestartSec=5
StartLimitInterval=60s
StartLimitBurst=3
StandardOutput=append:/home/$USER/logs/svc_dbox-rclone-mnt.log

[Install]
WantedBy=default.target
```

enregistrer le fichier.

On modifie maintenant mergerfs

```jsx
service mergerfs stop
```

```jsx
nano /etc/systemd/system/mergerfs.service
```

Remplacer USER par le votre

```jsx
[Unit]
Description=gmedia mergerfs mount
Requires=rclone.service
After=rclone.service

[Service]
Type=forking
ExecStart=/usr/bin/mergerfs /home/USER/local=RW:/mnt/rclone/USER=NC:/mnt/dropbox=NC /home/USER/Medias -o rw,use_ino,allow_other,func.getattr=newest,category.action=all,category.cre>
ExecStop=/bin/fusermount -u /home/USER/Medias
KillMode=process
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

```jsx
sudo systemctl daemon-reload
```

```jsx
service rclone-dropbox start
```

```jsx
service mergerfs start
```

remplacer start par status pour confirmer que tout fonctionne correctement, vous pouvez également vérifier dans le /mnt/rclone et /mnt/dropbox que vous avez vos fichiers

### il faut ensuite relancer certain container

```jsx
docker restart sonarr radarr plex ""et tout ceux qui utilises les données Medias""
```

### Commande de migration des données (à faire depuis un VPS):

attention à vérifier si à la racine de google vous avez oui ou non un dossier correspondant à votre pseudo — `rclone lsd teamdrive_crypt:`

je vous conseil de faire dossier par dossier 

```jsx
rclone move -Pv teamdrive_crypt:kesurof/Films4K dropbox_crypt:Films4K --fast-list --max-backlog=2000000 --dropbox-batch-size 70 --dropbox-batch-mode async --dropbox-batch-timeout 20s --tpslimit-burst=1 --tpslimit=10 --transfers=8 --use-mmap --no-update-modtime --dropbox-chunk-size=64M --progress -v --max-transfer 9T --cutoff-mode=soft --drive-stop-on-download-limit
```

### Il faut également modifier cloudplow ou crop pour indiquer le nom du remote correspondant à Dropbox ainsi que le script de backup

- `/usr/local/bin/backup` il faut remplacer teamdrive_crypt par dropbox_crypt
- `/usr/local/bin/restore` il faut remplacer teamdrive_crypt par dropbox_crypt