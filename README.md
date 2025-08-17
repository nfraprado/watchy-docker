# Docker environment to compile and flash watch faces to Watchy

## Dependencies

* docker
* docker-buildx

## Building the docker image

Inside this repo, run:

```
docker buildx build -t watchy .
```

## Compiling & Flashing the watch face

Inside a watch face's folder, run:

```
docker run --rm -it --device=<your-tty-dev> --privileged -v "$(pwd)":/home/dockeruser/$(basename $(pwd)) -e DIR=$(basename $(pwd)) -e TTY=<your-tty-dev> watchy
```

taking care to substitute both occurences of `<your-tty-dev>` with the
corresponding tty device on your machine, which should look something like
`/dev/ttyACM0` if you're on Linux.
