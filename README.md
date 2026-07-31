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
  - Quick install script: `curl -fsSL https://get.docker.com -o install-docker.sh`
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

When you have Caddy running you're free to start up some other containers.

### (Optional) Next Steps
I recommend setting up [Authentik](https://goauthentik.io/) next for the ability to have Email invites for users and self serve password resets, [they also have a really great "Intergrations" section in there documentation for help with setting up oAuth/ldap login with *many, many apps*](https://integrations.goauthentik.io/media/jellyfin/)

## Helpful commands

### RSync Copy Command

For if you need to copy files to your server from your workstation

```sh
rsync -rltvzP --no-p --no-g /local/directory/ remotehostname:/remote/dircetory/

# example
rsync -rltvzP --no-p --no-g /home/cavedweller/Videos/DVDs/ remotehostname:/srv/containers/media/shared__media/movies/
```

## Notable Containers

### Authentik

Provides an out the box authenticationg gateway for use with other containers. one username multiple services, think "Login with Google" but "Login with MyNetwork"

[project](https://goauthentik.io/)

### Docktail

Basically Nginx for Tailscale, I know Caddy says that it's compatible with Tailscale but I couldn't get it to work and tbh I like the idea of keeping the proxy's seperate for internal/admin containers.

[project](https://docktail.org/)

### Jellyfin

Basically your own Netflix, fill it with your legally ripped media and you can stream it to most devices, TV apps available, the lot!

[project](https://jellyfin.org/)