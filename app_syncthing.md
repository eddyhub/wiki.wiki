# syncthing

#### Setup
```bash
useradd -m -s /usr/sbin/nologin -U syncthing
usermod -L syncthing
su syncthing
wget 'https://github.com/syncthing/syncthing/releases/download/v0.10.14/syncthing-linux-armv6-v0.10.14.tar.gz'
tar -xzvf syncthing-linux-armv6-v0.10.14.tar.gz
## set a link to new Version
./run-custom
```