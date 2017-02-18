# Why use Docker?
If you've never heard of Docker, no worries. Check here for more information: [What is Docker?](https://www.docker.com/what-docker)

- Images
  - Share
  - Commit
  - Validate
- Run Anywhere
  - Linux, Darwin, Windows
  - OCF, OCI, runc
  - Bluemix Containers, AWS
  - Docker Swarm, Kubernetes

# First things first
- To install Docker pick your platform from here: [Install Docker](https://www.docker.com/products/overview#/install_the_platform)

# Break down your Swift app

## Build
Start with least likely to change build instructions; put more likely to change
instructions towards the end of Dockerfile. This helps speed up build iterations.

For the complete reference of Dockerfile build instructions refer here: [Dockerfile Reference](https://docs.docker.com/engine/reference/builder)

- System dependencies
- Application source (fetch/unpack/build/compile)
- Entrypoint and default params
- Port declarations
- Build arguments for Dockerfile re-use
- Healthcheck

#### .dockerignore
In short, only upload parts of the build context that are necessary.

What is build context?
> Build context in terms of Docker is everything in the directory that contains your application's Dockerfile.
> By default Docker will upload everything in that directory as part of the build context.

Dockerfile instructions like `ADD` or `COPY` can take local paths relative to the parent directory of your Dockerfile.
> Important: you cannot reference paths that are outside of your build context, even with symlinks.

#### Fetch before build
This serves as a significant build speedup because you fetch your applications Swift dependencies prior to running
`$ swift build` Otherwise, they will be fetched everytime you need to run a `$ swift build` and if you are making iterative changes to Swift source files, this can add up to significant time.

```
COPY Package.swift .
RUN swift package fetch

# Some other things ... maybe

RUN swift build
```

#### Inheritance
Consider the scenario where you have many Swift services that all run on the same Swift version, and you want to Dockerize all of them.

Instead of copy/pasting the initial 3/4 of your Dockerfile to each service, extract that common 3/4 of the Dockerfile to a base service project.

```
FROM ubuntu:16.04

# Common Swift instructions like installing system packages, installing swift, etc
```

```
$ docker build -t base .
```

Then each of the Dockerfiles for your Swift services can inherit the base image layers and only be concerned with the service specific build instructions.

```
FROM base

# Service specific instructions

ENTRYPOINT []
CMD []
```

NOTE: This is useful for two reasons:
- Obviously DRY
- Smaller overall image storage, because the initial 3/4 of your Dockerfile is re-used for each service

There is this neat new Dockerfile instructions called `ONBUILD` which allows you to defer a build instruction until the image is built for a downstream service.
> This allows you to delegate instructions that have to run in downstream builds, while allowing downstream overrides

#### Debugging build errors
```
# NOTE: <checksum> is the last successful image layer
$ docker run --rm -it <checksum> bash
```

## Run
- Hostname/IPs
- Service Endpoints
- Resource quotas
- Storage
```
$ docker run
```

#### Memory
```
# NOTE: minimum is 4m
$ docker run -m 128m
```

#### Volumes
```
$ docker run -v /local/path:/container/path
```

#### Keys/Secrets

#### Monitoring
- New Relic
- Healthcheck
- Monit
- Supervisord
