Bring up a development envrionment:

First, run `npm install`:

* Command Prompt: `docker run --rm --workdir="/app" -v %cd%:/app node:16 npm install`
* PowerShell: `docker run --rm --workdir="/app" -v ${PWD}:/app node:16 npm install`

Then use `docker-compose` to bring up `ng serve`:

* `docker-compose up -d`

Give it a few minutes and visit [https://localhost:8080](https://localhost:8080).