FROM caddy:builder AS builder

# Build Caddy with the Cloudflare DNS plugin and optionally the Tailscale plugin for DNS challenges.
# See https://github.com/tailscale/caddy-tailscale
RUN xcaddy build \
    --with github.com/caddy-dns/cloudflare 

# Use the standard Caddy Alpine image
FROM caddy:alpine

COPY --from=builder /usr/bin/caddy /usr/bin/caddy
# Install nss-tools (Alpine's version of libnss3-tools)
RUN apk add --no-cache nss-tools