# A Quick Start With Docker Drupal Development

## Prerequisites
### Docker?
From [What is Docker](https://www.docker.com/whatisdocker)
> Docker allows you to package an application with all of its dependencies into a standardized unit for software development. Docker containers wrap up a piece of software in a complete filesystem that contains everything it needs to run: code, runtime, system tools, system libraries – anything you can install on a server. This guarantees that it will always run the same, regardless of the environment it is running in.

### OSX
Ensure that [Docker Toolbox](https://www.docker.com/toolbox) is installed.
### Linux
Install [docker](https://docs.docker.com/installation/ubuntulinux/) and [docker-compose](https://docs.docker.com/compose/install/).

## Quick Start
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
```
> docker-compose up
```

### Stopping the Stack
CONTROL-C

### Destroying and starting over
```
> docker-compose rm
```

## Persistence
Docker-compose will store the files persistently for you until you issue the `docker-compose rm`. They are stored in an interally managed path. If you wish to have the files quickly available, consider adding volume statements to the docker-compose.yml file that mounts local storage inside the container.