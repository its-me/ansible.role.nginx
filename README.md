# ansible role nginx

Installs nginx on Debian, configures it in `nginx.conf` and manages its sites in `sites-available` and `sites-enabled`.

## What it does

- Installs `nginx` from Debian through the `apt` role.
- Writes `nginx.conf` from variables, in place of the package's file and with the same values by default, except for more connections and open files, and HTTP/2. It includes the modules in `modules-enabled`, the drop-in files in `conf.d` and every file in `sites-enabled`; the role leaves `conf.d` and the modules as they are.
- Manages sites the Debian way: writes each site to its own file in `sites-available` and enables it with a link from `sites-enabled`. Disabling a site removes its link and keeps the file; removing it deletes both. Sites left out of `nginx_sites` stay as they are.
- Checks the whole configuration with `nginx -t` before the server uses it: an error fails the run, and a running server keeps its last good configuration.
- After a change, reloads the server, unless the run has just started it.
- With `nginx_letsencrypt_role_enabled` on, runs the `letsencrypt` role, which issues the certificates of the sites, adds the answers to its challenges to the sites and reloads the server with the issued certificates, also after renewals, see [below](#lets-encrypt).
- Enables and starts the `nginx` service with `nginx_enabled` on; otherwise disables and stops it, which is the default.

## Requirements

- [`apt`](https://github.com/its-me/ansible.role.apt) role, found by its short name: next to this role in `roles/`, or in the same collection
- [`letsencrypt`](https://github.com/its-me/ansible.role.letsencrypt) role, found the same way, only with `nginx_letsencrypt_role_enabled` on
- Debian 13 or later: the `http2` and `http3` directives need nginx 1.25.1. With an older nginx, set `nginx_http2` and `nginx_http3` to `null`, which leaves them out

## Variables

| Variable | Default | Description |
|---|---|---|
| `nginx_enabled` | `false` | Enable and start the service and reload it after a change; otherwise disable and stop it |
| `nginx_packages` | `['nginx']` | Packages to install |
| `nginx_config_dir` | `/etc/nginx` | Configuration directory |
| `nginx_sites_available_dir` | `<config_dir>/sites-available` | Directory of the site files |
| `nginx_sites_enabled_dir` | `<config_dir>/sites-enabled` | Directory of the links to the enabled sites |
| `nginx_log_dir` | `/var/log/nginx` | Directory of the default log files; the package creates it |
| `nginx_sites` | `[]` | Sites, see below |
| `nginx_http_listen` | `['80', '[::]:80']` | Listeners for HTTP that `https_redirect` adds; a host without IPv6 needs only the first |
| `nginx_letsencrypt_role_enabled` | `false` | Run the `letsencrypt` role, which issues the certificates of the sites, see [below](#lets-encrypt); only with `nginx_enabled` on |
| `nginx_letsencrypt_certificates` | `[]` | Certificates the `letsencrypt` role issues, in the format of its `letsencrypt_certificates`, which this variable replaces |
| `nginx_refuse_unknown` | `false` | Refuse requests for names no site has, over HTTP, HTTPS and HTTP/3, see [below](#examples) |
| `nginx_refuse_site` | see [defaults](defaults/main.yml) | The site that refuses them, `default` |
| `nginx_sites_override` | `{}` | Changes to sites by their names, see [below](#changing-sites-of-other-roles) |

### Main configuration

Each variable sets a directive of `nginx.conf`, and the defaults are the values of the package's file, except for `nginx_worker_connections`, `nginx_worker_rlimit_nofile`, `nginx_http2` and `nginx_http3`. The directives with a `null` default stay commented in the file until their variable is set, so nginx uses its own default; the commented value is the one from the package's file or an example. The others are always written and need a value. Values are written as they are: put `on` and `off` in quotes, as YAML reads them as booleans otherwise.

| Variable | Default | Directive |
|---|---|---|
| `nginx_user` | `www-data` | `user` |
| `nginx_workers` | `auto` | `worker_processes` |
| `nginx_worker_cpu_affinity` | `auto` | `worker_cpu_affinity` |
| `nginx_worker_connections` | `1024` | `worker_connections`, for each worker, counting connections to clients and upstreams: a proxied request takes two |
| `nginx_worker_rlimit_nofile` | 4 × `nginx_worker_connections` | `worker_rlimit_nofile`, for each worker; a connection takes one file, and another while a file is served or a response buffered on disk, so keep it at least twice the connections |
| `nginx_multi_accept` | `null` | `multi_accept` |
| `nginx_sendfile` | `'on'` | `sendfile` |
| `nginx_tcp_nopush` | `'on'` | `tcp_nopush` |
| `nginx_tcp_nodelay` | `null` | `tcp_nodelay` |
| `nginx_keepalive_timeout` | `null` | `keepalive_timeout` |
| `nginx_types_hash_max_size` | `2048` | `types_hash_max_size` |
| `nginx_server_tokens` | `'off'` | `server_tokens` |
| `nginx_server_names_hash_bucket_size` | `null` | `server_names_hash_bucket_size` |
| `nginx_server_name_in_redirect` | `null` | `server_name_in_redirect` |
| `nginx_default_type` | `application/octet-stream` | `default_type` |
| `nginx_http2` | `'on'` | `http2`, for all sites that don't set their own |
| `nginx_http3` | `'off'` | `http3`, for the sites with a `quic` listener, see [below](#http3) |
| `nginx_ssl_protocols` | `TLSv1.2 TLSv1.3` | `ssl_protocols` |
| `nginx_ssl_ciphers` | `null` | `ssl_ciphers` |
| `nginx_ssl_prefer_server_ciphers` | `'off'` | `ssl_prefer_server_ciphers` |
| `nginx_ssl_ecdh_curve` | `null` | `ssl_ecdh_curve` |
| `nginx_ssl_dhparam` | `null` | `ssl_dhparam`, a file already on the host |
| `nginx_ssl_session_cache` | `null` | `ssl_session_cache`, such as `shared:TLS:10m` |
| `nginx_ssl_buffer_size` | `null` | `ssl_buffer_size` |
| `nginx_access_log` | `<log_dir>/access.log` | `access_log`, with a format after the path if needed |
| `nginx_error_log` | `<log_dir>/error.log` | `error_log`, with a level after the path if needed |
| `nginx_gzip` | `'on'` | `gzip` |
| `nginx_gzip_vary` | `null` | `gzip_vary` |
| `nginx_gzip_proxied` | `null` | `gzip_proxied` |
| `nginx_gzip_comp_level` | `null` | `gzip_comp_level` |
| `nginx_gzip_buffers` | `null` | `gzip_buffers` |
| `nginx_gzip_http_version` | `null` | `gzip_http_version` |
| `nginx_gzip_types` | `null` | `gzip_types`, separated by spaces; without it only `text/html` is compressed |

These variables add the `Strict-Transport-Security` header to all sites. Browsers that have seen it refuse plain HTTP for the host until it expires, so turn it on only when every site has HTTPS. A `server` or `location` block with an `add_header` of its own doesn't inherit it.

| Variable | Default | Description |
|---|---|---|
| `nginx_ssl_hsts` | `false` | Add the header |
| `nginx_ssl_hsts_max_age` | `31536000` | Seconds browsers remember it |
| `nginx_ssl_hsts_include_subdomains` | `false` | Extend it to all subdomains |
| `nginx_ssl_hsts_preload` | `false` | Allow browsers to ship the domain in their preload lists, which is slow to undo |
| `nginx_ssl_hsts_always` | `true` | Add it to error responses too |

### Sites

Each item of `nginx_sites` is a site:

| Key | Default | Description |
|---|---|---|
| `name` | | File name in `sites-available` and `sites-enabled`, such as `example.com` |
| `listen` | | List of addresses and ports with their parameters, such as `443 ssl` or `'[::]:443 ssl'`; without it nginx listens on port 80 |
| `options` | | Other directives of the `server` block, as text; left out, the file isn't written and the role manages only its link |
| `locations` | `[]` | `location` blocks inside the `server` block, see below |
| `upstreams` | `[]` | `upstream` blocks at the top of the file, see below |
| `extras` | | Directives between the `upstream` blocks and the `server` block, as text, such as a `map` block |
| `https_redirect` | `false` | Redirect plain HTTP requests to HTTPS, see [below](#https) |
| `https_redirect_port` | `443` | Port of HTTPS the redirect goes to |
| `http_locations` | `[]` | `location` blocks for HTTP only, in the format of `locations`: with `https_redirect` they answer instead of the redirect; a site that listens on a port of `nginx_http_listen` itself has them in its own block; other sites ignore them |
| `enabled` | `true` | Link the file from `sites-enabled`; `false` removes the link and keeps the file |
| `state` | `present` | `absent` removes the link and the file |

The role writes the braces of the `server`, `location`, `if` and `upstream` blocks; `options` holds only what goes between them, one directive per line without the semicolon at its end, which the role adds. Comments go on lines of their own. A block without a key here, such as `limit_except` or a `map` in `extras`, is written with its braces. A site is one `server` block, with another for HTTP with `https_redirect`.

Each item of `locations` and `http_locations`:

| Key | Description |
|---|---|
| `name` | What follows `location`, such as `/`, `= /health` or `~ \.php$` |
| `options` | Directives of the block, as text |
| `ifs` | `if` blocks, written before `options`: each has the condition without parentheses in `name` and its directives in `options` |

Each item of `upstreams`:

| Key | Description |
|---|---|
| `name` | Name of the upstream, used as `proxy_pass http://<name>;`; unique across all sites |
| `servers` | List of servers, each with its port and parameters, such as `10.0.0.1:8080 weight=5` |
| `groups` | List of inventory groups, whose hosts are added as servers by their inventory names |
| `ports` | Port of the servers from `groups` |
| `options` | Parameters of the servers from `groups`, such as `max_fails=3 weight=5` |

A site without `options` manages a file put in `sites-available` by a package or by hand, such as the package's `default` site, which answers on port 80 with the nginx welcome page.

### Changing sites of other roles

A role that runs this one passes on its own `nginx_sites`. `nginx_sites_override` changes these sites on a host or in a group without copying them. It maps the names of the sites to the changes:

| Key | Description |
|---|---|
| `listen_add` | List added to `listen` of the site |
| `options_add` | Text added at the end of `options` of the site |
| `http_locations_add` | List added to `http_locations` of the site |
| any key of a site, except `name` | Replaces the key of the site, such as all its `locations` |

```yaml
nginx_sites_override:
  app:
    listen_add:
      - 8443 ssl
    options_add: |
      access_log /var/log/nginx/app.log
```

The name `'*'` applies to all sites of `nginx_sites` with `options`, before the changes by name, but not to the site of `nginx_refuse_unknown`:

```yaml
nginx_sites_override:
  '*':
    http_locations_add:
      - name: = /health
        options: |
          return 200 ok
```

The changes apply on every run of the role that has a site with the name in `nginx_sites`; the other names are ignored, so check the spelling. Values can't use variables of the role the site comes from, as they aren't defined in the other plays that run this role.

## Usage

```yaml
nginx_enabled: true
nginx_sites:
  # turn off the welcome page of the package
  - name: default
    enabled: false
  - name: example.com
    upstreams:
      - name: app
        servers:
          - 127.0.0.1:8000
          - 127.0.0.1:8001 backup
    listen:
      - 80
      - '[::]:80'
    options: |
      server_name example.com
      root /var/www/example.com
    locations:
      - name: /
        options: |
          try_files $uri @app
      - name: '@app'
        ifs:
          - name: $request_method = TRACE
            options: |
              return 405
        options: |
          proxy_pass http://app
          proxy_set_header Host $host
  # kept for later, not served
  - name: old.example.com
    enabled: false
  - name: test.example.com
    state: absent
```

The file of `example.com`:

```nginx
upstream app {
    server 127.0.0.1:8000;
    server 127.0.0.1:8001 backup;
}

server {
    listen 80;
    listen [::]:80;
    server_name example.com;
    root /var/www/example.com;

    location / {
        try_files $uri @app;
    }

    location @app {
        if ($request_method = TRACE) {
            return 405;
        }
        proxy_pass http://app;
        proxy_set_header Host $host;
    }
}
```

### Examples

The main configuration, with more connections, compression of more types and a warning level for the error log:

```yaml
nginx_worker_connections: 4096
nginx_keepalive_timeout: 30
nginx_error_log: /var/log/nginx/error.log warn
nginx_gzip_vary: 'on'
nginx_gzip_types: text/plain text/css application/json application/javascript image/svg+xml
```

Each example below is an item of `nginx_sites`, or a few that belong together.

A static site:

```yaml
nginx_sites:
  - name: static.example.com
    listen:
      - 80
      - '[::]:80'
    options: |
      server_name static.example.com
      root /var/www/static.example.com
      index index.html
    locations:
      - name: /
        options: |
          try_files $uri $uri/ =404
      - name: ~* \.(css|js|png|svg|woff2)$
        options: |
          expires 30d
          access_log off
```

<a id="https"></a>HTTPS, with a redirect from HTTP. `https_redirect` adds a `server` block for HTTP before the one of the site, in the same file. It listens on `nginx_http_listen`, by default `80` and `[::]:80`, has the `server_name` of `options` and redirects everything to HTTPS, on port 443 or `https_redirect_port`. The site itself then lists only its listeners for HTTPS. nginx doesn't accept a certificate that doesn't exist, so it has to be on the host already, or come from [Let's Encrypt](#lets-encrypt):

```yaml
nginx_sites:
  - name: secure.example.com
    https_redirect: true
    listen:
      - 443 ssl
      - '[::]:443 ssl'
    options: |
      server_name secure.example.com
      root /var/www/secure.example.com

      # comments and blank lines are kept
      ssl_certificate /etc/ssl/certs/secure.example.com.pem
      ssl_certificate_key /etc/ssl/private/secure.example.com.key
      add_header Strict-Transport-Security "max-age=31536000" always
```

<a id="lets-encrypt"></a>HTTPS with a certificate from Let's Encrypt. With `nginx_letsencrypt_role_enabled` on, this role runs the [`letsencrypt`](https://github.com/its-me/ansible.role.letsencrypt) role, which issues the certificates of `nginx_letsencrypt_certificates`. They are in the format of its `letsencrypt_certificates`, which has no effect here; its other variables, such as `letsencrypt_email`, apply as they are:

```yaml
nginx_enabled: true
nginx_letsencrypt_role_enabled: true
nginx_letsencrypt_certificates:
  - name: example.com
    domains:
      - example.com
      - www.example.com

nginx_sites:
  - name: example.com
    https_redirect: true
    listen:
      - 443 ssl
      - '[::]:443 ssl'
    options: |
      server_name example.com www.example.com
      root /var/www/example.com
      ssl_certificate /etc/letsencrypt/live/example.com/fullchain.pem
      ssl_certificate_key /etc/letsencrypt/live/example.com/privkey.pem
```

- The sites get the location that answers the challenges the way `nginx_sites_override` changes them, in `http_locations_add` of `'*'`. So each domain needs a site with `https_redirect`, or one that listens on port 80 itself and has no `return` or `rewrite` outside its locations.
- The first time, a site starts with a self-signed placeholder in place of its certificate, until the certificate is issued in the same run.
- If a certificate can't be issued, the run stops, and the server keeps the sites with the certificates they have.
- Keep the variable on: a run without it removes the location from the sites it writes, and the renewals fail. It has to be on also where another role runs this one with sites that need it.

<a id="http3"></a>HTTP/3, which runs over UDP. `nginx_http3` alone changes nothing: each site also needs a `quic` listener next to its `ssl` one, and an `Alt-Svc` header that tells browsers about it. UDP port 443 has to be open in the firewall. With several sites on the port, only one of them has `reuseport`; with `nginx_refuse_unknown` on, the site `default` has it already:

```yaml
nginx_http3: 'on'
nginx_sites:
  - name: fast.example.com
    listen:
      - 443 ssl
      - '[::]:443 ssl'
      - 443 quic reuseport
      - '[::]:443 quic reuseport'
    options: |
      server_name fast.example.com
      root /var/www/fast.example.com
      ssl_certificate /etc/ssl/certs/fast.example.com.pem
      ssl_certificate_key /etc/ssl/private/fast.example.com.key
      add_header Alt-Svc 'h3=":443"; ma=86400' always
```

A reverse proxy with WebSocket support, using a `map` block in `extras`. The map keeps its braces, but its lines need no semicolons either:

```yaml
nginx_sites:
  - name: chat.example.com
    upstreams:
      - name: chat
        servers:
          - 127.0.0.1:3000
    extras: |
      map $http_upgrade $connection_upgrade {
          default upgrade
          ''      close
      }
    listen:
      - 80
    options: |
      server_name chat.example.com
    locations:
      - name: /
        options: |
          proxy_pass http://chat
          proxy_http_version 1.1
          proxy_set_header Host $host
          proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for
          proxy_set_header X-Forwarded-Proto $scheme
          proxy_set_header Upgrade $http_upgrade
          proxy_set_header Connection $connection_upgrade
```

Load balancing over the hosts of an inventory group. With `host1` and `host2` in the group `backend`, the upstream gets `server host1:8080 max_fails=3 fail_timeout=10s;` and the same for `host2`, so nginx has to be able to resolve these names. `servers` can be added next to `groups`, with their own port and parameters:

```yaml
nginx_sites:
  - name: api.example.com
    upstreams:
      - name: api
        groups:
          - backend
        ports: 8080
        options: max_fails=3 fail_timeout=10s
        servers:
          - 127.0.0.1:8080 backup
    listen:
      - 80
    options: |
      server_name api.example.com
    locations:
      - name: /
        options: |
          proxy_pass http://api
      - name: = /health
        options: |
          access_log off
          default_type text/plain
          return 200 "ok\n"
```

Conditions and nested blocks. `ifs` are written before the `options` of their location; other blocks, such as `limit_except`, go into `options` with their braces:

```yaml
nginx_sites:
  - name: files.example.com
    listen:
      - 80
    options: |
      server_name files.example.com
      root /var/www/files.example.com
    locations:
      - name: /
        ifs:
          - name: $http_user_agent ~* (curl|wget)
            options: |
              return 403
          - name: -f $document_root/maintenance.html
            options: |
              return 503
        options: |
          limit_except GET {
              allow 192.0.2.0/24
              deny all
          }
          autoindex on
      - name: ~ /\.
        options: |
          deny all
```

PHP through PHP-FPM, which the role doesn't install:

```yaml
nginx_sites:
  - name: php.example.com
    listen:
      - 80
    options: |
      server_name php.example.com
      root /var/www/php.example.com
      index index.php
    locations:
      - name: /
        options: |
          try_files $uri $uri/ /index.php?$args
      - name: ~ \.php$
        options: |
          include snippets/fastcgi-php.conf
          fastcgi_pass unix:/run/php/php-fpm.sock
```

Refusing requests for unknown names, which otherwise reach the first site on the port:

```yaml
nginx_refuse_unknown: true
```

The role then writes the site `default`, in place of the package's:

```nginx
server {
    listen 80 default_server;
    listen [::]:80 default_server;
    listen 443 ssl default_server;
    listen [::]:443 ssl default_server;
    server_name _;
    ssl_reject_handshake on;
    return 444;
}
```

- With `nginx_http3: 'on'` it also has `quic` listeners, with `reuseport`, so leave `reuseport` out of the other sites on port 443.
- The role writes it on every run, also when another role runs this one with its own `nginx_sites`. No other site can have the name `default` or be a `default_server` on these ports.
- To change it, such as on a host with IPv6 turned off, set its `listen` in `nginx_sites_override` under `default`.
- Turning the variable off leaves the site as it is: remove it with `state: absent` in `nginx_sites`.

Ansible variables work in every key:

```yaml
app_domain: app.example.com
app_port: 9000

nginx_sites:
  - name: '{{ app_domain }}'
    listen:
      - 80
    options: |
      server_name {{ app_domain }}
    locations:
      - name: /
        options: |
          proxy_pass http://127.0.0.1:{{ app_port }}
```

## Tags

| Tag | Tasks |
|---|---|
| `nginx` | All tasks |
| `packages` | Package installation |
| `config` | `nginx.conf`, sites and the check of the configuration |
| `service` | Daemon and the check of the configuration |

## Testing

The Molecule scenario in `molecule/default` runs the role in an unprivileged Debian container, which runs nginx through its init script. It sets a few variables of `nginx.conf`, disables the package's `default` site, adds an enabled site and a disabled one, changes two sites through `nginx_sites_override`, checks that a second run changes nothing and verifies the package, `nginx.conf`, the files and links of the sites and the responses of the enabled site, one of them through its upstreams. It then checks that an invalid site fails the run before the server uses it, that the server keeps serving its sites, and that `state: absent` removes the site. Last, it turns on `nginx_refuse_unknown` and requests a known and an unknown name over HTTP, HTTPS and HTTP/3, and checks the redirects, also to another port. It doesn't cover `nginx_letsencrypt_role_enabled`: the scenario of the `letsencrypt` role has a test server for certificates.

```bash
docker run --rm -v /var/run/docker.sock:/var/run/docker.sock -v "$PWD:$PWD" -w "$PWD" -e HOME=/tmp ghcr.io/its-me/ansible:molecule test
```

The scenario uses the `containers` driver, so it runs under Podman too, with the Podman socket mounted instead:

```bash
podman run --rm -v "$XDG_RUNTIME_DIR/podman/podman.sock:/run/podman/podman.sock" --security-opt label=disable -v "$PWD:$PWD" -w "$PWD" -e HOME=/tmp ghcr.io/its-me/ansible:molecule test
```

## License

[GPL-3.0-or-later](LICENSE)
