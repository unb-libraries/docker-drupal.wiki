### Environment Variables
* `MYSQL_HOSTNAME` - (Required) The hostname of the MySQL server for the Drupal instance. This is not included in the image.
* `MYSQL_PORT` - (Required) The hostname of the MySQL server for the Drupal instance. This is not included in the image.

If a MySQL container is on the same docker host, uses port 3306 and is linked to the drupal container via ```--link``` , the above two environment variables do not need to be set.

* `MYSQL_ROOT_PASSWORD` - (Required) The root password for the MySQL server.
* `DRUPAL_DB_PASSWORD` - (Required) The password the drupal framework should assert to access the database.
* `DRUPAL_ADMIN_ACCOUNT_NAME` - (Optional) The admin account name. If not set, 'admin' will be used.
* `DRUPAL_ADMIN_ACCOUNT_PASS` - (Optional) The admin account password. If not set, 'admin' will be used.

### Overriding the Makefile and Install Profile
* `DRUPAL_SITE_ID` - (Optional) A unique string slug, (8 characters maximum) uniquely identifying the site install. This is only necessary if you have multiple installs from this image connecting to the same database host or wish to override the default makefile and install profile.

By passing `DRUPAL_SITE_ID` and ADDing :

* A makefile named `DRUPAL_SITE_ID.yml` to `$TMP_DRUPAL_BUILD_DIR/DRUPAL_SITE_ID.yml`
* A full install profile named `DRUPAL_SITE_ID` to `$TMP_DRUPAL_BUILD_DIR/DRUPAL_SITE_ID/`

The build process can be controlled to create any configuration desired.