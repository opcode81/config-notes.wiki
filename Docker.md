


# Docker Notes

## Installing Docker in WSL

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