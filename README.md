# Example Voting App

A simple distributed application running across multiple Docker containers.

## Getting started

Download [Docker Desktop](https://www.docker.com/products/docker-desktop) for Mac or Windows. [Docker Compose](https://docs.docker.com/compose) will be automatically installed. On Linux, make sure you have the latest version of [Compose](https://docs.docker.com/compose/install/).

This solution uses Python, Node.js, .NET, with Redis for messaging and Postgres for storage.

Run in this directory to build and run the app:

```shell
docker compose up
```

The `vote` app will be running at [http://localhost:8080](http://localhost:8080), and the `results` will be at [http://localhost:8081](http://localhost:8081).

Alternately, if you want to run it on a [Docker Swarm](https://docs.docker.com/engine/swarm/), first make sure you have a swarm. If you don't, run:

```shell
docker swarm init
```

Once you have your swarm, in this directory run:

```shell
docker stack deploy --compose-file docker-stack.yml vote
```

## Run the app in Kubernetes

The folder k8s-specifications contains the YAML specifications of the Voting App's services.

Run the following command to create the deployments and services. Note it will create these resources in your current namespace (`default` if you haven't changed it.)

```shell
kubectl create -f k8s-specifications/
```

The `vote` web app is then available on port 31000 on each host of the cluster, the `result` web app is available on port 31001.

To remove them, run:

```shell
kubectl delete -f k8s-specifications/
```

## Architecture

![Architecture diagram](architecture.excalidraw.png)

* A front-end web app in [Python](/vote) which lets you vote between two options
* A [Redis](https://hub.docker.com/_/redis/) which collects new votes
* A [.NET](/worker/) worker which consumes votes and stores them in…
* A [Postgres](https://hub.docker.com/_/postgres/) database backed by a Docker volume
* A [Node.js](/result) web app which shows the results of the voting in real time

## Notes

The voting application only accepts one vote per client browser. It does not register additional votes if a vote has already been submitted from a client.

This isn't an example of a properly architected perfectly designed distributed app... it's just a simple
example of the various types of pieces and languages you might see (queues, persistent data, etc), and how to
deal with them in Docker at a basic level.


## Vote image pull-request check

The Vote image smoke test workflow builds the existing image from ./vote/Dockerfile with the ./vote build context, starts it with port 80 mapped to the runner, and retries GET / for up to 60 seconds until it receives HTTP 200. It prints container logs on startup failure or timeout and always removes the test container. It runs on pull requests with read-only repository contents permission; it does not publish an image or require secrets.

To run the equivalent check locally from the repository root (Docker must be available):

~~~bash
set -euo pipefail
cleanup() { docker rm --force vote-smoke >/dev/null 2>&1 || true; }
trap cleanup EXIT

docker build --tag vote-smoke:local --file ./vote/Dockerfile ./vote
docker run --detach --name vote-smoke --publish 8080:80 vote-smoke:local
for attempt in $(seq 1 30); do
  status=$(curl --silent --output /dev/null --write-out '%{http_code}' --max-time 2 http://127.0.0.1:8080/ || true)
  if [[ "$status" == "200" ]]; then
    echo "Vote app returned HTTP 200 on attempt ${attempt}."
    exit 0
  fi
  if [[ "$(docker inspect --format '{{.State.Running}}' vote-smoke 2>/dev/null || true)" != "true" ]]; then
    docker logs vote-smoke || true
    exit 1
  fi
  sleep 2
done
docker logs vote-smoke || true
exit 1
~~~

The smoke test only verifies that the vote web app starts and serves its root page. It does not test vote submission, Redis connectivity, or the full multi-service application.

The hosted pull-request run passed for tested commit f264db05a383d178b87a9fcbafb6ad484d2690e9 (the pull-request merge commit), from source commit 40112efc54b3eb2aca8d9ae070910f61ff091a6e. The ubuntu-24.04 runner reported Docker 28.0.4, curl 8.5.0, and GNU Bash 5.2.21.
