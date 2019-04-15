# Debian/Ubuntu

* Install docker

```
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | apt-key add -
apt-key fingerprint 0EBFCD88
add-apt-repository \
   "deb [arch=amd64] https://download.docker.com/linux/debian jessie stable"
apt-get -y update
apt-get -y install docker-ce
```

* Get the project

```
git clone git@github.com:praetorian-inc/purple-team-attack-automation.git
cd purple-team-attack-automation
```
* Modify LHOST and exposed ports

```
echo "version: '3'
services:
  ms:
    environment:
    # example of setting LHOST
      LHOST: 0.0.0.0
    # example of adding more ports
    ports:
      - 8080:8080
      - 443:443
      - 80:80
" > docker-compose.local.override.yml
```

* Build the container

```
docker-compose build
```

* Run the container

```
./docker/bin/msfconsole
```

* If you get permissions issues about access to a metasploit folder:

```
chmod -R ugo+rw ~/.msf4
```