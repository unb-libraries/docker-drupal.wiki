# The Really Really Really Quick Start Guide
Using OSX? In a hurry? Not looking for long-winded explanations or nattering about how this all works?

## Prerequisites
Before proceeding, ensure that the [Prerequisites](https://github.com/unb-libraries/docker-drupal/wiki#Prerequisites) have been installed.

## Start

### Init and Configure Docker-Machine (OSX)
If you are using Docker Toolbox, you first may need to initialize a docker-machine VM. This only needs to be done once. 
```
# Initialize the VM
> docker-machine create -d virtualbox docker-vm
Creating VirtualBox VM...
Creating SSH key...
Starting VirtualBox VM...
Starting VM...
To see how to connect Docker to this machine, run: docker-machine env docker-vm

# Configure docker/compose to use this machine as the running slave.
> eval "$(docker-machine env docker-vm)"
```

### Start the stack
```
> git clone git://github.com/unb-libraries/docker-drupal.git drupal-docker-dev
> cd drupal-docker-dev
> docker-compose up
```

### Access the stack
```
> docker-machine ip docker-vm
192.168.99.100
```
Then, visit [http://192.168.99.100/](http://192.168.99.100/).

## Further Info
Honestly, You really should read the entire documentation.

Continue with
[Getting Started](https://github.com/unb-libraries/docker-drupal/wiki/1.-Getting-Started)...