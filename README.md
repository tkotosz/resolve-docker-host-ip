# resolve-docker-host-ip

> **No longer needed.** Docker can add this host entry itself (Docker 20.10 and later), on Linux too:
> `docker run --add-host=host.docker.internal:host-gateway ...`, or in Docker Compose:
> ```yaml
> extra_hosts:
>   - "host.docker.internal:host-gateway"
> ```
> The Docker image stays available on Docker Hub for existing builds.

On MAC and Windows the `host.docker.internal` hostname resolves to the docker gateway host IP by default, but on Linux this is not available yet.
This shell script is for adding the same `host.docker.internal` entry to the hosts file in the container on Linux.

[Docker image](https://hub.docker.com/repository/docker/tkotosz/resolve-docker-host-ip) is also available.

## Usage

```
FROM alpine

# Install required iproute2 package (required by the resolve-docker-host-ip script) 
RUN apk add iproute2

# Install resolve docker host IP script
COPY --from=tkotosz/resolve-docker-host-ip /usr/bin/resolve-docker-host-ip /usr/local/bin/resolve-docker-host-ip

...

# Wrap the entry point (sleep infinity in this case) so that the host IP is resolved when the container started
ENTRYPOINT ["/usr/local/bin/resolve-docker-host-ip","sleep","infinity"]
```

See `Dockerfile` in the `test` folder for example.
