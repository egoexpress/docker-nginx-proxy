# docker-nginx-proxy

This Docker compose setup provides a nginx reverse proxy based on the excellent [nginx-proxy container](https://github.com/nginx-proxy/nginx-proxy) by Jason Wilder et al. and the [companion Let's Encrypt container](https://github.com/nginx-proxy/acme-companion) by Nicolas Duchon, Yves Blusseau et al., all in one.

One simply needs to clone this repository and start everything up with docker-compose using

    docker compose -p proxy up -d

Now you can start your containers providing the environment variables _VIRTUAL_HOST_ (with the hostname used for reverse proxying), _LETSENCRYPT_HOST_ and _LETSENCRYPT_EMAIL_ (with the hostname for the [Let's Encrypt](letsencrypt.org) certificate and the email address for notify emails).

The compose file expects an existing external Docker network named `proxy_frontend`; the proxied containers join it as well.

## Images and updates

Both images are pinned in `docker-compose.yml`. Renovate opens pull requests when upstream publishes a new release; merging one is what rolls the change out. On the host, update the checkout and apply the pin with

    git pull
    docker compose -p proxy pull
    docker compose -p proxy up -d

The deployment runs this checkout from `/repos/docker-nginx-proxy`; adjust the paths in `docker-compose.yml` if it lives elsewhere.

## Local configuration

Everything local is configuration passed to the upstream image; no custom image is built.

- `vhost.d/default_location` keeps the ACME http-01 challenge reachable for every vhost, even when a vhost enables `auth_basic` or `auth_request`.
- `files/body_size.conf` allows uploads up to 100 MB but reads them through a small buffer, so larger bodies spill to a temp file instead of pinning worker memory.
- `files/server_tokens.conf` hides the nginx version in responses.
- `ENABLE_IPV6=true` makes the proxy listen on IPv6 as well.
- `TRUST_DOWNSTREAM_PROXY=false` is set because the proxy is the edge: no CDN or tunnel sits in front of it, so client-supplied `X-Forwarded-*` headers must not be trusted.

TLS uses the upstream `Mozilla-Intermediate` policy. Certificates are issued and renewed by acme-companion. OCSP stapling is off by default; set `ENABLE_OCSP_STAPLING=true` to turn it on (the 1.11.6 template this setup used before always had it on).

## Tests

`.github/workflows/smoke-test.yml` pulls the image pinned in `docker-compose.yml` and runs `test/smoke.sh` against it: it starts the proxy with the local conf.d files, a throwaway certificate and a backend, then checks HTTPS, HTTP/2, the hidden server version and the HTTP-to-HTTPS redirect. Locally:

    docker pull nginxproxy/nginx-proxy:1.11.8
    ./test/smoke.sh nginxproxy/nginx-proxy:1.11.8
