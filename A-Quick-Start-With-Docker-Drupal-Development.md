# A Quick Start With Docker Drupal Development

## Prerequisites
Ensure that [Docker Toolbox](https://www.docker.com/toolbox) is installed.

## Quick Start
Create a new folder on your computer. Inside that folder, create a file named _docker-compose.yml_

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
  build: drupal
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

Save the file.

## Starting the Stack
```
> docker-compose up
```

## Stopping the Stack
CONTROL-C

## Destroying and starting over
```
> docker-compose rm
```