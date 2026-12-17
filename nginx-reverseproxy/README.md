# WireGuard installation and configuration - on Linux
In this tutorial, we set up a reverse proxy with NGINX and trusted HTTPS certificates from letsencrypt. We will install it directly on a Linux server and expose a sample web application.

We will use the free and open-source Web Server NGINX.

Project Homepage: https://www.nginx.com/

Video: https://youtu.be/DyXl4c2XN-o

## Prerequisites

- Linux Server running Ubuntu 20.04 LTS or newer

You can still install Nginx on a Linux Server that is not running Ubuntu, however, this may require different commands!

`sudo apt install nginx` on Ubuntu 20.04 and 22.04 is nginx 1.18. Step 6 uses `ssl_protocols` on that build. It does not use `ssl_conf_command`. Nginx added that directive in 1.19.4, so 1.18 rejects it and will not start. Ubuntu 24.04's nginx package is 1.24 and has the directive.

## Installation and Configuration

1. Install Nginx

```bash
sudo apt update

sudo apt install nginx
```

After you have installed NGINX, you can find the configuration files in the `/etc/nginx` folder.

2. Use NGINX as a reverse proxy

To enable the reverse proxy feature in NGINX, we will create a new **default** configuration file in the `/etc/nginx/sites-enabled` directory.

Note, you should never allow direct access to your app, otherwise, users could possibly just bypass the reverse proxy. I’ve changed the listening address from `0.0.0.0` to `127.0.0.1`, that our app is only accepting connections from localhost.

```nginx
server {
        listen 80 default_server;
        listen [::]:80 default_server;

        server_name research.the-digital-life.com;

        location / {
                proxy_pass http://127.0.0.1:5000;
        }
}
```

The `proxy_pass` argument will forward all incoming client requests to this server to our app. You can easily change the protocol, IP, or port to whatever your app or website is listening to.

3. (optional) Additional arguments

If you want to specify further arguments, you can do this within the `server {}` section or directly in the `location / {}` section. For example, I will add the `proxy_set_header` directive to pass the Host-Header which may be required by some apps or websites exposed by the proxy.

```nginx
location / {
        proxy_pass http://127.0.0.1:5000;
proxy_set_header Host $host
}
```

4. Add trusted SSL Certificates from Letsencrypt

Now, let’s obtain trusted HTTPS certificates for our application. It’s also best practice to redirect all unencrypted HTTP connections to HTTPS. This is relatively easy with certbot and letsencrypt certificates. The certbot will obtain free certificates and also handle the renewal process automatically. To do that we will install certbot and also a plugin for our NGINX server.

```bash
sudo apt install certbot python3-certbot-nginx
```

Once we have installed those packages, we can obtain our certificates.

```bash
sudo certbot --nginx -d research.the-digital-life.com
```

It will ask you if you want to redirect all traffic from HTTP to HTTPS. Select yes (2). This automatically makes some changes to our NGINX default configuration.

```nginx
server {

  server_name research.the-digital-life.com;
 
  location / {
    proxy_pass http://127.0.0.1:5000;
  }

    listen [::]:443 ssl ipv6only=on; # managed by Certbot
    listen 443 ssl; # managed by Certbot
    ssl_certificate /etc/letsencrypt/live/research.the-digital-life.com/fullchain.pem; # managed by Certbot
    ssl_certificate_key /etc/letsencrypt/live/research.the-digital-life.com/privkey.pem; # managed by Certbot
    include /etc/letsencrypt/options-ssl-nginx.conf; # managed by Certbot
    ssl_dhparam /etc/letsencrypt/ssl-dhparams.pem; # managed by Certbot

}
server {
    if ($host = research.the-digital-life.com) {
        return 301 https://$host$request_uri;
    } # managed by Certbot

  listen 80 default_server;
  listen [::]:80 default_server;

  server_name research.the-digital-life.com;
    return 404; # managed by Certbot
}
```

5. (optional) Test auto-renewal

```bash
certbot renew --dry-run
```

6. Require TLS 1.3 and AES-256

The server block Certbot writes includes `/etc/letsencrypt/options-ssl-nginx.conf` in that same `server`. That file sets `ssl_protocols TLSv1.2 TLSv1.3`. `ssl_dhparam` points at a 2048-bit Diffie-Hellman file, which TLS 1.2 uses and TLS 1.3 does not. Static RSA key transport is also TLS 1.2.

nginx ORs every `ssl_protocols` value in one server, including lines pulled in by `include`. A second `ssl_protocols TLSv1.3;` under the include keeps TLS 1.2. Do not add `ssl_protocols` in the server block.

Edit the single directive in the included file:

```bash
sudo sed -i -E 's/^[[:space:]]*ssl_protocols[[:space:]].*/ssl_protocols TLSv1.3;/' \
  /etc/letsencrypt/options-ssl-nginx.conf
grep -n ssl_protocols /etc/letsencrypt/options-ssl-nginx.conf
```

`grep` must print one line, `ssl_protocols TLSv1.3;`. After a certbot package upgrade, check that line again. The `ssl_dhparam` line can stay; it does not turn TLS 1.2 back on.

`ssl_protocols` on a shared 443 address comes from the default server. This tutorial has one 443 server, and it includes that file.

AES-256 for TLS 1.3 is `ssl_conf_command Ciphersuites TLS_AES_256_GCM_SHA384;`. Check the build before adding it:

```bash
nginx -v
```

Add the line in the 443 server, after the Certbot include, only when that version is 1.19.4 or newer (Ubuntu 24.04 apt nginx is 1.24):

```nginx
ssl_conf_command Ciphersuites TLS_AES_256_GCM_SHA384;
```

Ubuntu 20.04 and 22.04 apt nginx is 1.18. Do not add `ssl_conf_command` there. `nginx -t` fails with an unknown directive and nginx does not start. TLS 1.3-only from the options file still applies. OpenSSL's TLS 1.3 defaults on that build include `TLS_AES_256_GCM_SHA384` and also AES-128-GCM and ChaCha20; 1.18 cannot drop the other two.

Ubuntu 22.04 can load a nginx that has the directive from the official stable packages: [nginx.org Ubuntu packages](https://nginx.org/en/linux_packages.html#Ubuntu). Those packages read `/etc/nginx/conf.d/*.conf`, not `sites-enabled`, so move the server file before `nginx -t`. Ubuntu 20.04 is not in that package list. After `nginx -v` reports 1.19.4 or newer, add the cipher line above. Then:

```bash
sudo nginx -t && sudo systemctl reload nginx
```

Do not set `ssl_ecdh_curve` to a classical-only list. On nginx linked with OpenSSL 3.5 or later, the default group list starts with the hybrid `X25519MLKEM768` (RFC 10024). Ubuntu 20.04, 22.04, and 24.04 apt builds are older than OpenSSL 3.5, so they do not offer that group. Naming `X25519MLKEM768` on those builds keeps nginx from starting. RSA certificates are not post-quantum; this step moves the key exchange.