# Data Persistence
By default, docker-compose will store the files persistently for you until you issue `docker-compose rm`. They are stored in an internally managed path. The container disks will persist until you destroy the containers themselves.

## Mounting Local Files Into Containers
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