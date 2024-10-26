- For syncing your cloud drive. Make sure to sync under `.volume` folder of the repo to persist the data in the container.
```sh
sudo apt install nextcloud-desktop
```

- troubleshoot docker. start docker

```sh
# donno why always permission needs to be reassigned. you may simply prefix it with sudo.
sudo usermod -aG docker $USER
newgrp docker
sudo chmod 777 /var/run/docker.sock
```

```sh
# start docker daemon
sudo dockerd
```
```sh
# to run in bg
sudo dockerd > /var/log/dockerd.log 2>&1 &
```