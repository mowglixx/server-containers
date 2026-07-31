# server-containers
Docker Compose Files for some containers I like

## Software list

All this needs to be obtained before spinning up a single container.

### Workstation
- [VS Code](https://code.visualstudio.com/)
  - [Remote Development Extension](https://code.visualstudio.com/docs/remote/remote-overview)
- SSH key generated and authorised by the server

### Server

- Docker
  - Docker Compose (should already come with docker)
- SSH
  - root login disabled
  - interactive login (password login) disabled
  - Key from workstation tested and working

## Getting Started

All the containers in this repo share a network to be used for caddy, the below steps assume you have the same setup [as above](#software-list)

### 1. create a docker network called frontend
```sh
docker network create frontend --ipv6=false
```

### 2. Configure caddy

```sh
code .
cd caddy
cp Caddyfile.sample Caddyfile
cp .env.sample .env
```

At this point you'll want to configure the `Caddyfile` and `.env` file with your services, if you're happy with the defaults subdomains just change `example.com` to whatever your domain is and fill out your cloudflare deets.

### 3. Fire 'er up!

after running the below command you can keep an eye on the startup and just press <kbd>Ctrl+C</kbd> to exit the logs

```
docker compose up -d --build
docker compose logs --follow
```

### 4. Profit!

when you have Caddy running you're free to start up some other containers, I recommend setting up [Authentik](https://goauthentik.io/) next for the ability to have Email invites for users and self serve password resets, [they also have a really great "Intergrations" section in there documentation for help with setting up oAuth/ldap login with *many, many apps*](https://integrations.goauthentik.io/media/jellyfin/)

## Server Copy Command if you need to copy files to your server

```sh
rsync -rltvzP --no-p --no-g /local/directory/ remotehostname:/remote/dircetory/
```