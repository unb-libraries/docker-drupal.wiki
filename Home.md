# Quickstart : Docker Drupal Development
## Introduction
This wiki provides a method to quickly get started with Drupal development in docker by using docker and docker-compose.

### Docker?
From [What is Docker](https://www.docker.com/whatisdocker):
> Docker allows you to package an application with all of its dependencies into a standardized unit for software development. Docker containers wrap up a piece of software in a complete filesystem that contains everything it needs to run: code, runtime, system tools, system libraries – anything you can install on a server. This guarantees that it will always run the same, regardless of the environment it is running in.

### Docker-Compose?
From [Overview of Docker Compose](https://docs.docker.com/compose/):
> Compose is a tool for defining and running multi-container applications with Docker. With Compose, you define a multi-container application in a single file, then spin your application up in a single command which does everything that needs to be done to get it running.

## Prerequisites
### OSX
Ensure that [Docker Toolbox](https://www.docker.com/toolbox) is installed.
### Linux
Install [docker](https://docs.docker.com/installation/ubuntulinux/) and [docker-compose](https://docs.docker.com/compose/install/).

## Starting the Containers
### Create the docker-compose.yml file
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

### Starting the Stack
Docker-compose can be started one of two ways : in the foreground and daemon mode. It is recommended that you start docker-compose in the foreground while learning, as it is the most verbose. 
#### In the Foreground
```
> docker-compose up
```
Once started, the foreground process can be stopped with CONTROL-C.

#### Daemon Mode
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

## Persistence
Docker-compose will store the files persistently for you until you issue `docker-compose rm`. They are stored in an internally managed path. The container disks will persist until you destroy the containers themselves.

### Destroying and starting over
```
> docker-compose rm
Going to remove drupaldev_drupal_1, drupaldev_mysql_1, drupaldev_dnsdock_1
Are you sure? [yN] y
```

### Mounting Local Files Into Containers
If you wish to have the files quickly available, consider adding volume statements to the docker-compose.yml file that mounts local storage inside the container. As an example:


```
> mkdir -p ./data/mysql
> mkdir -p ./data/drupal
> vi docker-compose.yml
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
  volumes:
    - ./data/mysql:/var/lib/mysql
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
  volumes:
    - ./data/drupal:/var/www/html
```

The command `docker-compose rm` will no longer remove the database or webtree. Files may be edited in `./data/drupal' with your favourite IDE. 