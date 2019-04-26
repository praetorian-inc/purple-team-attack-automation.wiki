# Debian/Ubuntu

Source: https://github.com/rapid7/metasploit-framework/tree/master/docker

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

* Now you need to set the `COMPOSE_FILE` environment variable to load your local override.

```
echo "COMPOSE_FILE=./docker-compose.yml:./docker-compose.override.yml:./docker-compose.local.override.yml" >> .env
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

* Run `reload_all` so modules will show up when you search