# Mounting Local Files Into Containers
If you wish to have the files quickly available, consider adding volume statements to the docker-compose.yml file that mounts local storage inside the container. As an example:


```
# Create The Volume Paths
> mkdir -p ./data/mysql
> mkdir -p ./data/drupal

# Edit the docker-compose file to mount the volumes
> vi docker-compose.yml

mysql:
  image: mysql
  command: mysqld --skip-name-resolve
  environment:
    MYSQL_ROOT_PASSWORD: drupal
    MYSQL_USER: drupal
    MYSQL_PASSWORD: drupal
    MYSQL_DATABASE: drupal
  expose:
    - "3306"
  volumes:
    - ./data/mysql:/var/lib/mysql
drupal:
  image: unblibraries/drupal:apache
  links:
    - mysql:mysql
  expose:
   - "80"
  ports:
    - "80:80"
  environment:
    MYSQL_ROOT_PASSWORD: drupal
    DRUPAL_DB_PASSWORD: drupal
  volumes:
    - ./data/drupal:/var/www/html
```

The command `docker-compose rm` will no longer remove the database or webtree. Files may be edited in `./data/drupal' with your favourite IDE.

Continue with 
[Overriding the Image Configuration, Makefile or Install Profile](https://github.com/unb-libraries/docker-drupal/wiki/3.-Overriding-the-Image-Configuration,-Makefile-or-Install-Profile)...