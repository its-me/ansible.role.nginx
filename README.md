# ansible role nginx

Installs nginx on Debian and manages its sites in `sites-available` and `sites-enabled`.

## What it does

- Installs `nginx` from Debian through the `apt` role. `nginx.conf` stays as the package installed it, and includes every file in `sites-enabled`.
- Manages sites the Debian way: writes each site to its own file in `sites-available` and enables it with a link from `sites-enabled`. Disabling a site removes its link and keeps the file; removing it deletes both. Sites left out of `nginx_sites` stay as they are.
- Checks the whole configuration with `nginx -t` before the server uses it: an error fails the run, and a running server keeps its last good configuration.
- After a change, reloads the server, unless the run has just started it.
- Enables and starts the `nginx` service with `nginx_enabled` on; otherwise disables and stops it, which is the default.

## Requirements

- [`apt`](https://github.com/its-me/ansible.role.apt) role, found by its short name: next to this role in `roles/`, or in the same collection

## Variables

| Variable | Default | Description |
|---|---|---|
| `nginx_enabled` | `false` | Enable and start the service and reload it after a change; otherwise disable and stop it |
| `nginx_packages` | `['nginx']` | Packages to install |
| `nginx_config_dir` | `/etc/nginx` | Configuration directory |
| `nginx_sites_available_dir` | `<config_dir>/sites-available` | Directory of the site files |
| `nginx_sites_enabled_dir` | `<config_dir>/sites-enabled` | Directory of the links to the enabled sites |
| `nginx_sites` | `[]` | Sites, see below |

### Sites

Each item of `nginx_sites` is a site:

| Key | Default | Description |
|---|---|---|
| `name` | | File name in `sites-available` and `sites-enabled`, such as `example.com` |
| `options` | | Directives of the `server` block, as text; left out, the file isn't written and the role manages only its link |
| `locations` | `[]` | `location` blocks inside the `server` block, see below |
| `upstreams` | `[]` | `upstream` blocks at the top of the file, see below |
| `extras` | | Directives between the `upstream` blocks and the `server` block, as text, such as a `map` block |
| `enabled` | `true` | Link the file from `sites-enabled`; `false` removes the link and keeps the file |
| `state` | `present` | `absent` removes the link and the file |

The role writes the braces of the `server`, `location`, `if` and `upstream` blocks; `options` holds only what goes between them, one directive per line without the semicolon at its end, which the role adds. Comments go on lines of their own. A block without a key here, such as `limit_except` or a `map` in `extras`, is written with its braces. A site is one `server` block, so a redirect from HTTP to HTTPS is a site of its own.

Each item of `locations`:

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
    options: |
      listen 80
      listen [::]:80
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

Each example is an item of `nginx_sites`, or a few that belong together.

A static site:

```yaml
nginx_sites:
  - name: static.example.com
    options: |
      listen 80
      listen [::]:80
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

HTTPS, with a second site that redirects HTTP to it. The certificate has to be on the host already, as the role doesn't manage certificates:

```yaml
nginx_sites:
  - name: secure.example.com
    options: |
      listen 443 ssl
      listen [::]:443 ssl
      server_name secure.example.com
      root /var/www/secure.example.com

      # comments and blank lines are kept
      ssl_certificate /etc/ssl/certs/secure.example.com.pem
      ssl_certificate_key /etc/ssl/private/secure.example.com.key
      add_header Strict-Transport-Security "max-age=31536000" always
  - name: secure.example.com-redirect
    options: |
      listen 80
      listen [::]:80
      server_name secure.example.com
      return 301 https://$host$request_uri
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
    options: |
      listen 80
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
    options: |
      listen 80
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
    options: |
      listen 80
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
    options: |
      listen 80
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

Catch-all sites for requests to unknown names: the first replaces the `default` site of the package and drops HTTP requests, the second refuses TLS handshakes:

```yaml
nginx_sites:
  - name: default
    options: |
      listen 80 default_server
      server_name _
      return 444
  - name: default-ssl
    options: |
      listen 443 ssl default_server
      ssl_reject_handshake on
```

Ansible variables work in every key:

```yaml
app_domain: app.example.com
app_port: 9000

nginx_sites:
  - name: '{{ app_domain }}'
    options: |
      listen 80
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
| `config` | Sites and the check of the configuration |
| `service` | Daemon and the check of the configuration |

## Testing

The Molecule scenario in `molecule/default` runs the role in an unprivileged Debian container, which runs nginx through its init script. It disables the package's `default` site, adds an enabled site and a disabled one, checks that a second run changes nothing and verifies the package, the files and links of the sites and the responses of the enabled site, one of them through its upstreams. It then checks that an invalid site fails the run before the server uses it, that the server keeps serving its sites, and that `state: absent` removes the site.

```bash
docker run --rm -v /var/run/docker.sock:/var/run/docker.sock -v "$PWD:$PWD" -w "$PWD" -e HOME=/tmp ghcr.io/its-me/ansible:molecule test
```

The scenario uses the `containers` driver, so it runs under Podman too, with the Podman socket mounted instead:

```bash
podman run --rm -v "$XDG_RUNTIME_DIR/podman/podman.sock:/run/podman/podman.sock" --security-opt label=disable -v "$PWD:$PWD" -w "$PWD" -e HOME=/tmp ghcr.io/its-me/ansible:molecule test
```

## License

[GPL-3.0-or-later](LICENSE)
