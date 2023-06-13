### Création du remote Dropbox :

lancer rclone config depuis votre ordinateur afin de créer un nouveau remote avec votre token dropbox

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

Remplacer USER par le votre, vous devez également vérifier gid et uid

```jsx
[Unit]
Description=Dropbox (rclone-cache)
AssertPathIsDirectory=/mnt/dropbox
After=network-online.target

[Service]
User=USER
Group=USER
Type=notify
ExecStart=/usr/bin/rclone mount -vv \
  --config=/home/USER/.config/rclone/rclone.conf \
  --allow-other --gid 1000 --uid 1000 \
  --allow-non-empty \
  --vfs-cache-mode full \
  --vfs-cache-max-size 600G \
  --cache-dir=/home/USER/.config/rclone/cache \
  dropbox_crypt: \
  /mnt/dropbox/
ExecStop=/bin/fusermount -uz /mnt/dropbox
Restart=always
RestartSec=5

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

```jsx
rclone move -Pv teamdrive_crypt: dropbox_crypt: --fast-list --max-backlog=2000000 --tpslimit-burst=1 --tpslimit=7 --transfers=7 --use-mmap --no-update-modtime --max-transfer 9T --cutoff-mode=soft --delete-empty-src-dirs --bwlimit 120M --drive-stop-on-download-limit --log-file="/mnt/cache/logs/rclone_sync_gdrive_dropbox_crypt.log"
```

### Il faut également modifier cloudplow ou crop pour indiquer le nom du remote correspondant à Dropbox