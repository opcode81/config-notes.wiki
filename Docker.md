


# Docker Notes

## Installing Docker in WSL

### With Docker Desktop

Just install Docker Desktop and then enable the WSL distro (must be WSL 2) in the Docker Desktop interface.

1. Shut down all WSL instances:

       wsl --shutdown

2. Open Docker Desktop and go to Settings / Resources / WSL Integration. Enable the distro and apply.

### Without Using Docker Desktop

    snap install docker
    apt-get install docker.io

To also install docker-compose:

    apt install docker-compose-v2

Start docker service:

    sudo service docker start


## Docker Basics

Image:
 * template for the creation of a container
 * created via `docker build` from a `Dockerfile`

Container:
 * (named) instance of an image that can be run


## Usage

See the [The Ultimate Docker Cheat Sheet](https://dockerlabs.collabnix.com/docker/cheatsheet/)