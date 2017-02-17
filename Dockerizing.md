## Dockerizing Swift Apps

### Why you should invoke the Dockers
If you've never heard of Docker, no worries. For more detailed information go here: [What is Docker?](https://www.docker.com/what-docker)

- Images
  - Share
  - Commit
  - Validate
- Run Anywhere
  - Linux, Darwin, Windows
  - OCF, OCI, runc
  - Bluemix Containers, AWS
  - Docker Swarm, Kubernetes

### First things first; simply put
- To install Docker pick your platform from here: [Install Docker](https://www.docker.com/products/overview#/install_the_platform)
- Image
- Container
- Buildtime vs. Runtime

### Case study: break down Swift app

#### Build
Start with least likely to change build instructions; put more likely to change
instructions towards the end of Dockerfile.

https://docs.docker.com/engine/reference/builder

- System dependencies
- Application source (fetch/unpack/build/compile)
- Entrypoint and default params
- Port declarations
- Build arguments for Dockerfile re-use
- Healthcheck

#### ,dockerignore

#### Fetch before build

#### Inheritance
- Parent/Child layer Inheritance
- ONBUILD

#### Run
- Hostname/IPs
- Service Endpoints
- Resource quotas
- Storage

### Debugging build errors
```
# NOTE: <checksum> is the last successful image layer
$ docker run --rm -it <checksum> bash
```

### Get running!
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

### Keys/Secrets

### Monitoring
- New Relic
- Healthcheck
- Monit
- Supervisord
