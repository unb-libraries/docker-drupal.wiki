# Easy Drupal Development with Docker-Compose
## Introduction
This wiki provides a method to quickly get started with Drupal development in docker by using docker and docker-compose.

### Docker?
From [What is Docker](https://www.docker.com/whatisdocker):
> Docker allows you to package an application with all of its dependencies into a standardized unit for software development. Docker containers wrap up a piece of software in a complete filesystem that contains everything it needs to run: code, runtime, system tools, system libraries – anything you can install on a server. This guarantees that it will always run the same, regardless of the environment it is running in.

### Docker-Compose?
From [Overview of Docker Compose](https://docs.docker.com/compose/):
> Compose is a tool for defining and running multi-container applications with Docker. With Compose, you define a multi-container application in a single file, then spin your application up in a single command which does everything that needs to be done to get it running.

### Docker Toolbox?
From [Docker Toolbox](https://www.docker.com/toolbox):
> The Docker Toolbox is an installer to quickly and easily install and setup a Docker environment on your computer. Available for both Windows and Mac, the Toolbox installs Docker Client, Machine, Compose (Mac only), Kitematic and VirtualBox.

When using Docker-Toolbox all of your `docker` and `docker-compose` commands will actually run on a VM that was created in Virtualbox when you installed Docker-Toolbox, not your OSX machine.

## Prerequisites
### OSX
Ensure that [Docker Toolbox](https://www.docker.com/toolbox) is installed.
### Linux
Install [docker](https://docs.docker.com/installation/ubuntulinux/) and [docker-compose](https://docs.docker.com/compose/install/).

## Ready?
Jump to [Getting Started](https://github.com/unb-libraries/docker-drupal/wiki/1.-Getting-Started) or [The Really Really Really Quick Start Guide](https://github.com/unb-libraries/docker-drupal/wiki/0.-The-Really-Really-Really-Quick-Start-Guide)