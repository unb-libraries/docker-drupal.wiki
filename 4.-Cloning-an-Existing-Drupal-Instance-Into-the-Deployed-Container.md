# Cloning an Existing Drupal Instance Into the Deployed Container
If [key based access via SSH](https://www.digitalocean.com/community/tutorials/how-to-configure-ssh-key-based-authentication-on-a-linux-server) is enabled on the server of an existing Drupal instance, the init process can clone that instance to the docker container.

First, ensure that you are using a [custom makefile and install profile](https://github.com/unb-libraries/docker-drupal/wiki/3.-Overriding-the-Image-Configuration,-Makefile-or-Install-Profile) that matches the deployed Drupal site.

Then, edit the docker-compose.yml file to inject the following environment variables into the Drupal container:
* `DRUSH_TRANSFER_USER` - (Optional) The user account on the existing server.
* `DRUSH_TRANSFER_KEY` - (Optional) The contents of the private keyfile used to authenticate to the existing server.
* `DRUSH_TRANSFER_HOST` - (Optional) The hostname of the existing server.
* `DRUSH_TRANSFER_PATH` - (Optional) The path on the server to the existing Drupal installation.
* `DRUSH_TRANSFER_URI` - (Optional) The URI (usually 'default') of the existing instance.

Since the DRUSH_TRANSFER_KEY needs to contain several lines, you need to enclose the private keyfile in quotes, ensuring that newlines are represented by \n.

As an example:

```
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
    DRUSH_TRANSFER_KEY: "-----BEGIN RSA PRIVATE KEY-----\nMbx2cZolx8vOIfagS8HME2YzyJHE9ulFCytbtzE5gYUOtVCJtpe07TCi5pswyRP\nMbx2cZolx8vOIfagS8HME2YzyJHE9ulFCytbtzE5gYUOtVCJtpe07TCi5pswyRP\nMbx2cZolx8vOIfagS8HME2YzyJHE9ulFCytbtzE5gYUOtVCJtpe07TCi5pswyRP\nMbx2cZolx8vOIfagS8HME2YzyJHE9ulFCytbtzE5gYUOtVCJtpe07TCi5pswyRP\nMbx2cZolx8vOIfagS8HME2YzyJHE9ulFCytbtzE5gYUOtVCJtpe07TCi5pswyRP\nMbx2cZolx8vOIfagS8HME2YzyJHE9ulFCytbtzE5gYUOtVCJtpe07TCi5pswyRP\nMbx2cZolx8vOIfagS8HME2YzyJHE9ulFCytbtzE5gYUOtVCJtpe07TCi5pswyRP\nMbx2cZolx8vOIfagS8HME2YzyJHE9ulFCytbtzE5gYUOtVCJtpe07TCi5pswyRP\Mbx2cZolx8vOIfagS8HME2YzyJHE9ulFCytbtzE5gYUOtVCJtpe07TCi5pswyRP\nMbx2cZolx8vOIfagS8HME2YzyJHE9ulFCytbtzE5gYUOtVCJtpe07TCi5pswyRP\nMbx2cZolx8vOIfagS8HME2YzyJHE9ulFCytbtzE5gYUOtVCJtpe07TCi5pswyRP\nMbx2cZolx8vOIfagS8HME2YzyJHE9ulFCytbtzE5gYUOtVCJtpe07TCi5pswyRP\nMbx2cZolx8vOIfagS8HME2YzyJHE9ulFCytbtzE5gYUOtVCJtpe07TCi5pswyRP\nMbx2cZolx8vOIfagS8HME2YzyJHE9ulFCytbtzE5gYUOtVCJtpe07TCi5pswyRP\nMbx2cZolx8vOIfagS8HME2YzyJHE9ulFCytbtzE5gYUOtVCJtpe07TCi5pswyRP\nMbx2cZolx8vOIfagS8HME2YzyJHE9ulFCytbtzE5gYUOtVCJtpe07TCi5pswyRP\nMbx2cZolx8vOIfagS8HME2YzyJHE9ulFCytbtzE5gYUOtVCJtpe07TCi5pswyRP\nMbx2cZolx8vOIfagS8HME2YzyJHE9ulFCytbtzE5gYUOtVCJtpe07TCi5pswyRP\nMbx2cZolx8vOIfagS8HME2YzyJHE9ulFCytbtzE5gYUOtVCJtpe07TCi5pswyRP\nMbx2cZolx8vOIfagS8HME2YzyJHE9ulFCytbtzE5gYUOtVCJtpe07TCi5pswyRP\nMbx2cZolx8vOIfagS8HME2YzyJHE9ulFCytbtzE5gYUOtVCJtpe07TCi5pswyRP\nMbx2cZolx8vOIfagS8HME2YzyJHE9ulFCytbtzE5gYUOtVCJtpe07TCi5pswyRP\nMbx2cZolx8vOIfagS8HME2YzyJHE9ulFCytbtzE5gYUOtVCJtpe07TCi5pswyRP\nMbx2cZolx8vOIfagS8HME2YzyJHE9ulFCytbtzE5gYUOtVCJtpe07TCi5pswyRP\nMbx2cZolx8vOIfagS8HME2YzyJHE9ulFCytbtzE5gYUOtVCJtpe=\n-----END RSA PRIVATE KEY-----"
    DRUSH_TRANSFER_USER: drupaluser
    DRUSH_TRANSFER_HOST: remote.host.com
    DRUSH_TRANSFER_PATH: /var/www/html
    DRUSH_TRANSFER_URI: default
```