Bring up a development environment:

First, run `npm install`:

* Command Prompt: `docker run --rm --workdir="/app" -v %cd%:/app node:16 npm install`
* PowerShell: `docker run --rm --workdir="/app" -v ${PWD}:/app node:16 npm install`

Then use `docker-compose` to bring up `ng serve`:

* `docker-compose up -d`

Give it a few minutes and visit [https://localhost:8080](https://localhost:8080).

To find Docker container information run:
`docker ps`

To run a command within a specific container run:
`docker exec -it <container-id> <command>`


***

Bring up a stable version of the UI:

```
services:
  angular-ui:
    image: ghcr.io/game-stats/game-stats-ui:main
    ports:
      - 80:80

  flask-app:
    image: ghcr.io/game-stats/game-stats-engine:main
    ports:
      - 8080:8080

version: '3'
```
