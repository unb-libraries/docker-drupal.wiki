# Overriding the Image Configuration, Makefile or Install Profile
## Quick Method
A fast way to override the image-provided default makefile, install profile or webserver/PHP configuration, clone the _docker-drupal_ image source, edit it and build locally. To do so :

1. Clone the git repo to the docker-compose folder `git clone git://github.com/unb-libraries/docker-drupal.git drupal-docker-dev`
2. Check out the branch (apache/nginx) you wish to use `cd drupal-docker-dev; git checkout apache`
3. Change the line in _/docker-compose.yml_ `image: unblibraries/drupal:apache` to `build: drupal-docker-dev/`
4. Edit the appropriate files in drupal/*. 

Do note : before executing `docker-compose up`/`docker-compose start`, ensure you have run `docker-compose build` to build the custom image.

## Extension Method (Preferred)
Extend the docker image with a new one, using `FROM unblibraries/drupal:apache` in your _Dockerfile_. An example is available at [https://github.com/unb-libraries/docker-islandora-dev/tree/master/drupal](https://github.com/unb-libraries/docker-islandora-dev/tree/master/drupal)

Continue with 
[Cloning an Existing Drupal Instance Into the Deployed Container](https://github.com/unb-libraries/docker-drupal/wiki/4.-Cloning-an-Existing-Drupal-Instance-Into-the-Deployed-Container)...