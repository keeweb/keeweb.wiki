- [Setting Up WebDAV](#setting-up-webdav)
  - [Windows IIS + WebDAV](#windows-iis--webdav)
- [CORS Headers](#cors-headers)
- [Example Configurations](#example-configurations)
  - [Traefik](#traefik)
    - [Method: Dynamic](#method-dynamic)
    - [Method: Labels](#method-labels)
  - [Apache](#apache)
  - [Nginx](#nginx)
  - [Caddy](#caddy)
- [Custom Certificates](#custom-certificates)
- [IMAP mailbox backups](#imap-mailbox-backups)
- [Synology](#synology)
- [Hiding your WebDAV server](#hiding-your-webdav-server)

<br />

---

<br />

## Setting Up WebDAV
The following are some quick-start guides on how to get WebDAV going. These guides will not give every single detail, but they should get you going in the right direction.

<br />

### Windows IIS + WebDAV

To get Keeweb + WebDAV sync functioning utilizing IIS, ensure you install IIS on your system. Open **Powershell** with **administrative permissions** and run the following command:

```powershell
$feats = @("IIS-WebServerRole","IIS-WebServer","IIS-CommonHttpFeatures","IIS-HttpErrors","IIS-Security","IIS-RequestFiltering","IIS-WebServerManagementTools","IIS-DigestAuthentication","IIS-StaticContent","IIS-DefaultDocument","IIS-DirectoryBrowsing","IIS-WebDAV","IIS-BasicAuthentication","IIS-ManagementConsole");foreach ($feat in $feats) {Enable-WindowsOptionalFeature -Online -FeatureName $feat};New-SelfSignedCertificate -DnsName self-signed -CertStoreLocation cert:\LocalMachine\My;& "$env:windir\system32\inetsrv\InetMgr.exe";
```

<br />

After a few moments, IIS should install, and then **Internet Information Services Manager / IIS** should launch on your system.

You will need to create a user account which will be utilized to sign into your WebDAV server, open your Windows start menu, find **Run** and type the command `compmgmt.msc`.

This should open the **Computer Management** app. On the left side, expand the top menu, and locate the option **Users**.
- Computer Management (Local)
  - System Tools
    - Local Users and Groups
      - **Users**
      - Groups

<br />

On the **Users** tab, right-click in the white area and select **New User**. Create a new user which will be used to sign into WebDAV.

- Provide a password
- **`User must change password at logon`** must be **DISABLED**
- **`Account disabled`** must be **DISABLED**

<br />

> [!WARNING]
> If you leave _**User must change password at logon**_ enabled, and attempt to connect to your WebDAV server in Keeweb, you will receive a `401 - Unauthorized` error and will be unable to connect.

<br />

After the user is created, go back to the left-side menu and select **Groups**. In the list of groups, locate the group **`IIS_IUSRS`**, right-click and select **Properties**. 

The **Members** box at the bottom may be cleared. Click the **Add** button, and locate the user you just created in the earlier step. 

Type the base username and click **Check names** to the right. It should auto-fill the exact path to your new username. Save the change and close the window.

<br />

---

<br />

## CORS Headers

To load a WebDAV-located file from the web app, CORS must be enabled on your server. Numerous examples below show how to set up CORS on the various options such as:

- [Apache](#apache)
- [Caddy](#caddy)
- [Nginx](#nginx)
- [Traefik](#traefik)

<br />

> [!WARNING]
>  ❗ **`OPTIONS`** request must work **without** authorization.

<br />

---

<br />

## Example Configurations
Use the following example configurations as a guide for your own setup.

<br />

### Traefik
The following examples can be used with Traefik. Pick one of the following methods, either utilizing a dynamic config, or `docker-compose.yml` labels; do NOT pick both.

<br />

> [!WARNING]
> If you are not hosting WebDAV via a docker container, then you should pick the [dynamic config](#method-dynamic).

<br />

#### Method: Dynamic

The **dynamic configuration** method requires you to have created a dynamic config file, as well as specified a valid provider to load this file.

<br />

Open your Traefik's static configuration file **`static.yml`** and add the following:

```yml
providers:
    docker:
        endpoint: "unix:///var/run/docker.sock"
        exposedByDefault: false
        network: traefik
        watch: true
    file:
        filename: "/etc/traefik/dynamic.yml"
        watch: true
```

<br />

In the code above, we are creating two providers:

- Docker
- File _(which defines our `dynamic.yml` file)_

<br />

Also in your `static.yml`, you must define your **entrypoints**. In our example, we will create two:

- entryPoint `http` will be assigned to port `80`
- entryPoint `https` will be assigned to port `443`

<br />

```yml
    http:
        address: :80
        http:
            redirections:
                entryPoint:
                    to: https
                    scheme: https

    https:
        address: :443
```

<br />

Since KeeWeb WebDAV requires https / SSL, we added an additional set of instructions under `http / port 80` so that any http connections, are automatically re-directed to https / SSL.

You will understand what these entryPoints are for in a moment, once we create our **[dynamic config](#method-dynamic)** below.

Save your static file. Next, create a **`dynamic.yml`** and add the following:

```yml
http:
   middlewares:

        webdav-cors:
            headers:
                accessControlAllowMethods:
                    - "COPY"
                    - "DELETE"
                    - "GET"
                    - "HEAD"
                    - "LOCK"
                    - "MOVE"
                    - "OPTIONS"
                    - "POST"
                    - "PUT"
                    - "UNLOCK"
                accessControlAllowHeaders:
                    - "accept"
                    - "authorization"
                    - "cache-control"
                    - "content-type"
                    - "destination"
                    - "dnt"
                    - "if-match"
                    - "if-modified-since"
                    - "keep-alive"
                    - "origin"
                    - "overwrite"
                    - "user-agent"
                    - "x-accept"
                    - "x-accept-charset"
                    - "x-requested-with"
                accessControlAllowOriginList: "*"
                accessControlMaxAge: 1728000
                accessControlAllowCredentials: true
                accessControlExposeHeaders: "ETag"

        https-redirect:
            redirectScheme:
                scheme: "https"
                permanent: true

    routers:
        webdav-http:
            service: "webdav"
            rule: "Host(`webdav.localhost`) || Host(`webdav.{{ env "SERVER_DOMAIN" }}`)"
            entryPoints:
                - http
            middlewares:
                - https-redirect@file

        webdav-https:
            service: "webdav"
            rule: "Host(`webdav.localhost`) || Host(`webdav.{{ env "SERVER_DOMAIN" }}`)"
            entryPoints:
                - https
            middlewares:
                - webdav-cors

    services:
        webdav:
            loadBalancer:
                servers:
                    - url: "https://XX.XX.XX.XX:443"
```

<br />

Ensure you change the `rule` property to your desired domain.

```yml
rule: "Host(`webdav.localhost`) || Host(`webdav.domain.lan`)"
```

<br />

Earlier we created two **entryPoints**; `http` and `https`. The dynamic file is where these are used. As you can see in the code above, we've created two **Routers**; one for each entryPoint, and the entryPoints are assigned with the lines:

```yml
    routers:
        webdav-http:
            entryPoints:
                - http

        webdav-https:
            entryPoints:
                - https
```

<br />

We also assigned **middleware** to each router:

- **Router** `webdav-http` with **entryPoint** `http` is assigned the **middleware** `https-redirect@file`
  - This middleware means that any time someone tries to access webdav on port 80 / non-SSL; they'll be redirected to SSL / https/ port 443.
- **Router** `webdav-https` with **entryPoint** `https` is assigned the **middleware** `webdav-cors`.
  - This middleware contains our **CORS headers**, which are required for this to work.

<br />

Finally, we've created a **Service** with a **loadBalancer**; which will tell Traefik where to send the user when they attempt to access the URL `webdav.domain.lan`. You will need to set this URL to your true WebDAV address.

```yml
    services:
        webdav:
            loadBalancer:
                servers:
                    - url: "https://XX.XX.XX.XX:443"
```

<br />

If you have completed the steps above and set up a Traefik **[dynamic config file](#method-dynamic)**, you can **skip** the instructions below for setting WebDAV up using Traefik **[labels](#method-labels)**. You should not use both, as they will conflict.

<br />

#### Method: Labels

The alternative to using Traefik's **[dynamic config file](#method-dynamic)**, is to use hard-coded labels inside your **`docker-compose.yml`**. The downside to using labels over a dynamic config is that if you change your values later, you must restart Traefik. 

Whereas with a **[dynamic config](#method-dynamic)**, you can make changes to the config file, and changes are hot loaded automatically without a need to restart Traefik for those changes to take affect.

Open your container's **`docker-compose.yml`** and add the following:

```yml
services:
    webdav:
        container_name: webdav
        image: docker.io/jandi/webdav
        restart: unless-stopped
        volumes:
            - ./data/web:/var/www
        environment:
            - PUID=1000
            - PGID=1000
            - TZ=Europe/Berlin
            - WEBDAV_USERNAME=username
            - WEBDAV_PASSWORD=secret-password
        labels:

            #   Enable Traefik
            - traefik.enable=true

            #   Router > http
            - traefik.http.routers.webdav-http.rule=Host(`webdav.localhost`) || Host(`webdav.domain.lan`)
            - traefik.http.routers.webdav-http.service=webdav
            - traefik.http.routers.webdav-http.entrypoints=http
            - traefik.http.routers.webdav-http.middlewares=https-redirect@file

            #   Router > https
            - traefik.http.routers.webdav-https.rule=Host(`webdav.localhost`) || Host(`webdav.domain.lan`)
            - traefik.http.routers.webdav-https.service=webdav
            - traefik.http.routers.webdav-https.entrypoints=https
            - traefik.http.routers.webdav-https.tls=true
            - traefik.http.routers.webdav-https.tls.certresolver=cloudflare
            - traefik.http.routers.webdav-https.tls.domains[0].main=domain.lan
            - traefik.http.routers.webdav-https.tls.domains[0].sans=*.domain.lan

            #   Load Balancer
            - traefik.http.services.webdav.loadbalancer.server.port=443
            - traefik.http.services.webdav.loadbalancer.server.scheme=https

            #   CORS headers
            - traefik.http.middlewares.cors.headers.accessControlAllowMethods=COPY,DELETE,GET,HEAD,LOCK,MOVE,OPTIONS,POST,PUT,UNLOCK
            - traefik.http.middlewares.cors.headers.accessControlAllowOrigin=*
            - traefik.http.middlewares.cors.headers.accessControlAllowHeaders=authorization,dnt,keep-alive,user-agent,x-requested-with,if-modified-since,cache-control,content-type,x-accept-charset,x-accept,origin,accept,if-match,destination,overwrite'
            - traefik.http.middlewares.cors.headers.accessControlAllowCredentials=true
            - traefik.http.middlewares.cors.headers.accessControlMaxAge=1728000
```

<br />

### Apache

```apache
RewriteEngine on
RewriteCond %{REQUEST_METHOD} OPTIONS
RewriteRule ^(.*)$ blank.html [R=200,L,E=HTTP_ORIGIN:%{HTTP:ORIGIN}]

<Directory "/path/to/your/directory">
  AuthType "Basic"
  AuthName "Password Manager"
  AuthBasicProvider file
  AuthUserFile "/your/htpasswd.file"
  Require user someuser

  DAV On
  Options Indexes
  Header always set Access-Control-Allow-Origin "*"
  Header always set Access-Control-Allow-Headers "origin, content-type, cache-control, accept, authorization, if-match, destination, overwrite"
  Header always set Access-Control-Expose-Headers "ETag"
  Header always set Access-Control-Allow-Methods "GET, HEAD, POST, PUT, OPTIONS, MOVE, DELETE, COPY, LOCK, UNLOCK"
  Header always set Access-Control-Allow-Credentials "true"
</Directory>
```

<br />

### Nginx

```nginx
add_header 'Access-Control-Allow-Origin' '*' always;
add_header 'Access-Control-Allow-Credentials' 'true' always;
add_header 'Access-Control-Allow-Methods' 'GET, HEAD, POST, PUT, OPTIONS, MOVE, DELETE, COPY, LOCK, UNLOCK' always;
add_header 'Access-Control-Allow-Headers' 'Authorization,DNT,Keep-Alive,User-Agent,X-Requested-With,If-Modified-Since,Cache-Control,Content-Type,X-Accept-Charset,X-Accept,origin,accept,if-match,destination,overwrite' always;
add_header 'Access-Control-Expose-Headers' 'ETag' always;
add_header 'Access-Control-Max-Age' 1728000 always;
if ($request_method = 'OPTIONS') {
  add_header 'Content-Type' 'text/plain charset=UTF-8';
  add_header 'Content-Length' 0;
  add_header 'Access-Control-Allow-Origin' '*';
  add_header 'Access-Control-Allow-Credentials' 'true';
  add_header 'Access-Control-Allow-Methods' 'GET, HEAD, POST, PUT, OPTIONS, MOVE, DELETE, COPY, LOCK, UNLOCK';
  add_header 'Access-Control-Allow-Headers' 'Authorization,DNT,Keep-Alive,User-Agent,X-Requested-With,If-Modified-Since,Cache-Control,Content-Type,X-Accept-Charset,X-Accept,origin,accept,if-match,destination,overwrite';
  add_header 'Access-Control-Expose-Headers' 'ETag';
  add_header 'Access-Control-Max-Age' 1728000;
  return 204;
}
```

<br />

### Caddy

```caddy
your.domain.lan {
  basicauth /realurl user password
  webdav /realurl {
    scope /diskpath
  }
  cors / {
    origin *
    methods GET,HEAD,POST,PUT,OPTIONS,MOVE,DELETE,COPY,LOCK,UNLOCK,PROPFIND,MKCOL
    allow_credentials true
    max_age 1728000
    allowed_headers Authorization,DNT,X-CustomHeader,Keep-Alive,User-Agent,X-Requested-With,If-Modified-Since,Cache-Control,Content-Type,X-Accept-Charset,X-Accept,origin,accept,if-match,destination,overwrite
    exposed_headers ETag
  }
  rewrite /fake_url_for_kbdx  {
    if {method} not_is OPTIONS
    to /realurl/{path}
  }
  log /diskpathtolog
  errors /diskpathtoerrorlog
}
```

If you want KeeWeb to write files with PUT, instead of moving temporary file, you can change it with a switch in Settings &rarr; General.

<br />

---

<br />

## Custom Certificates

If your WebDAV server is using a self-signed or invalid certificate, you can use this command to open files in KeeWeb desktop app:
```bash
certutil -d sql:$HOME/.pki/nssdb -A -t TC -n "my_domain.lan" -i ~/ca.crt
```
On Windows, adding your CA to trusted certificates storage may help.

<br />

---

<br />

## IMAP mailbox backups

It's possible to backup files to your IMAP mailbox using [mailbox-backup](https://github.com/ErikOnBike/mailbox-backup) proxy (warning: this project is in beta for now).

<br />

---

<br />

## Synology

You can find some information in [this issue](https://github.com/keeweb/keeweb/issues/703#issuecomment-326404286).

<br />

---

<br />

## Hiding your WebDAV server

Keep in mind that your WebDAV server will be exposed to Internet, if you would like to expose KeeWeb together with it.  

To hide it, you can for example proxy requests to your internal WebDAV host and then point KeeWeb to the proxied address.