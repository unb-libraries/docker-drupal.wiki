# Getting started
Before proceeding, ensure that the [Prerequisites](https://github.com/unb-libraries/docker-drupal/wiki#Prerequisites) have been installed.

## Create the docker-compose.yml file
Create a new empty folder named drupal-docker. Inside that folder, create a file named _docker-compose.yml_:

```
dnsdock:
  image: tonistiigi/dnsdock
  volumes:
    - /var/run/docker.sock:/run/docker.sock
  ports:
    - 172.17.42.1:53:53/udp
mysql:
  image: mysql
  command: mysqld --skip-name-resolve
  dns: 172.17.42.1
  environment:
    - MYSQL_ROOT_PASSWORD=drupal
    - MYSQL_USER=drupal
    - MYSQL_PASSWORD=drupal
    - MYSQL_DATABASE=drupal
    - DNSDOCK_NAME=mysql
    - DNSDOCK_IMAGE=mysql
  expose:
   - "3306"
drupal:
  image: unblibraries/drupal:apache
  dns: 172.17.42.1
  links:
    - mysql:mysql
  expose:
   - "80"
  ports:
    - "80:80"
  environment:
    - MYSQL_ROOT_PASSWORD=drupal
    - DRUPAL_DB_PASSWORD=drupal
    - DNSDOCK_NAME=drupal
    - DNSDOCK_IMAGE=drupal
```

### All Options
Although the example file references the image `unblibraries/drupal:apache`, nginx can also be deployed by substituting the above for `unblibraries/drupal:nginx`.

See the [README.md](https://github.com/unb-libraries/docker-drupal/blob/nginx/README.md) file for all options currently supported. 

## Starting the Stack
Docker-compose can be started one of two ways : in the foreground and daemon mode. It is recommended that you start docker-compose in the foreground while learning, as it is the most verbose. 
### In the Foreground
```
> docker-compose up
```
Once started, the foreground process can be stopped with CONTROL-C.

### Daemon Mode
This behaves more like a traditional background process and messages and output are not shown.
```
> docker-compose start
```
Once started, the docker containers can be monitored with:
```
> docker ps
```
Or stopped with:
```
> docker-compose stop
```

## Access the Drupal instance
The instance can be accessed via the VirtualBox VM that runs the docker commands. This is typically 192.168.99.100.

## Destroy everything and starting over
```
> docker-compose rm
Going to remove drupaldev_drupal_1, drupaldev_mysql_1, drupaldev_dnsdock_1
Are you sure? [yN] y
```

## Persist Data
By default, docker-compose will store the files persistently for you until you issue `docker-compose rm`. They are stored in an internally managed path. These paths are not usually convenient. Continue onto 
[Persisting Data](https://github.com/unb-libraries/docker-drupal/wiki/Persistence-of-Data).