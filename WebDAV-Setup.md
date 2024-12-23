- [Setting Up WebDAV](#setting-up-webdav)
  - [Windows IIS + WebDAV](#windows-iis--webdav)
    - [Install](#install)
    - [Create Virtual Directory](#create-virtual-directory)
    - [Create Bindings](#create-bindings)
    - [SSL](#ssl)
    - [Authentication](#authentication)
    - [Create User \& Assign Group](#create-user--assign-group)
    - [WebDAV Authoring](#webdav-authoring)
    - [Restart WebDAV](#restart-webdav)
- [CORS Headers](#cors-headers)
- [Example Configurations](#example-configurations)
  - [Traefik](#traefik)
    - [Method: Dynamic](#method-dynamic)
    - [Method: Labels](#method-labels)
    - [Final Notes](#final-notes)
  - [Apache](#apache)
  - [Nginx](#nginx)
  - [Caddy](#caddy)
- [Custom Certificates](#custom-certificates)
- [IMAP mailbox backups](#imap-mailbox-backups)
- [Synology](#synology)
- [Secure your WebDAV server](#secure-your-webdav-server)
  - [Traefik](#traefik-1)
    - [Non-Cloudflare Users](#non-cloudflare-users)
    - [Cloudflare Users](#cloudflare-users)
    - [Applying Whitelist Middleware](#applying-whitelist-middleware)
      - [Method: Dynamic Config](#method-dynamic-config)
      - [Method: Labels](#method-labels-1)
  - [Additional Security Measures](#additional-security-measures)

<br />

---

<br />

## Setting Up WebDAV
The following are some quick-start guides on how to get WebDAV going. These guides will not give every single detail, but they should get you going in the right direction.

<br />

### Windows IIS + WebDAV

This section will explain how to quickly get IIS + WebDAV installed on your Windows system.

#### Install
To install IIS on your system, open **Powershell** with **admin** permissions.

<br />

<p align="center"><img style="width: 70%;text-align: center;" src="img/webdav/iis/01.gif"></p>

<br />

Run the following command:

```powershell
$feats = @("IIS-WebServerRole","IIS-WebServer","IIS-CommonHttpFeatures","IIS-HttpErrors","IIS-Security","IIS-RequestFiltering","IIS-WebServerManagementTools","IIS-DigestAuthentication","IIS-StaticContent","IIS-DefaultDocument","IIS-DirectoryBrowsing","IIS-WebDAV","IIS-BasicAuthentication","IIS-ManagementConsole");foreach ($feat in $feats) {Enable-WindowsOptionalFeature -Online -FeatureName $feat};New-SelfSignedCertificate -DnsName self-signed -CertStoreLocation cert:\LocalMachine\My;& "$env:windir\system32\inetsrv\InetMgr.exe";
```

<br />

<p align="center"><img style="width: 70%;text-align: center;" src="img/webdav/iis/02.gif"></p>

<br />

After a few moments, IIS should install, and then **Internet Information Services Manager / IIS** should launch on your system.

<br />

#### Create Virtual Directory

- In the left side **Connections** column, expand your computer name, expand **Sites**
- Right-click on **Default Web Site**
- Select **Add Virtual Directory**

<br />

<p align="center"><img style="width: 70%;text-align: center;" src="img/webdav/iis/03.png"></p>

<br />

- For **Alias**, type in **`WebDAV`**
- Under **Physical Path**, select the folder on your computer you want to make available via WebDAV
- Click **OK**

<br />

<p align="center"><img style="width: 70%;text-align: center;" src="img/webdav/iis/04.png"></p>

<br />

#### Create Bindings

Next, we need to create a **Binding**, go back to the IIS main window and perform the following:

- In the left-side **Connections** panel, locate **Default Website**
- Right-click on **Default Website** and select **Bindings**
- You can also find this button on the far right side of the IIS window

<br />

<p align="center"><img style="width: 70%;text-align: center;" src="img/webdav/iis/05.png"></p>

<br />

- Click the **Add** button on the far right side
- On the new window, for **Type**, select **`https`**
- Leave **IP Address** as **`All Unassigned`** unless you know what you are doing
- For **Port**, type **`8443`**
- The **Hostname** is _optional_
- Under **SSL Certificate**, select **`self-signed`**
  - This certificate was generated when we first ran the Powershell command
- Click **OK**

<br />

<p align="center"><img style="width: 70%;text-align: center;" src="img/webdav/iis/06.png"></p>

<br />

Once your binding is removed, go back to the **Edit Bindings** window and you may see http / port 80 in the list; you can delete this since Keeweb's WebDAV sync functionality cannot use it. Afterward, close the **Site Bindings** window as we are done with this section.

<br />

<p align="center"><img style="width: 70%;text-align: center;" src="img/webdav/iis/07.png"></p>

<br />

#### SSL

Next, we will adjust a few settings for **SSL**.

- In the left-side **Connections** panel, locate **Default Website** and select it
- In the middle of the interface, find and double-click **SSL**

<br />

<p align="center"><img style="width: 70%;text-align: center;" src="img/webdav/iis/08.png"></p>

<br />

- Enable **Require SSL**
- Under **Client Certificates**, select **`Ignore`**
- On the right-side, click **Apply**

<br />

<p align="center"><img style="width: 70%;text-align: center;" src="img/webdav/iis/09.png"></p>

<br />

#### Authentication

- In the left-side **Connections** panel, locate **Default Website** and select it
- In the middle of the interface, find and double-click **Authentication**

<br />

<p align="center"><img style="width: 70%;text-align: center;" src="img/webdav/iis/10.png"></p>

<br />

For our example, we will use the following:

> [!NOTE]
> Keeweb **`v1.19.0`** introduced support for **Digest Authentication**

- Set **Anonymous Authentication** to **`enabled`**
- Set **Basic Authentication** to **`enabled`**

<br />

<p align="center"><img style="width: 70%;text-align: center;" src="img/webdav/iis/11.png"></p>

<br />

#### Create User & Assign Group

You will need to create a user account which will be utilized to sign into your WebDAV server, open your Windows start menu, find **Run** and type the command:

```shell
compmgmt.msc
```

<br />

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

<p align="center"><img style="width: 70%;text-align: center;" src="img/webdav/iis/12.png"></p>

<br />

> [!WARNING]
> If you leave _**User must change password at logon**_ enabled, and attempt to connect to your WebDAV server in Keeweb, you will receive a `401 - Unauthorized` error and will be unable to connect.

<br />

After the user is created, go back to the left-side menu and select **Groups**. In the list of groups, locate the group **`IIS_IUSRS`**, right-click and select **Properties**. 

The **Members** box at the bottom may be cleared. Click the **Add** button, and locate the user you just created in the earlier step. 

Type the base username and click **Check names** to the right. It should auto-fill the exact path to your new username. Save the change and close the window.

<br />

<p align="center"><img style="width: 70%;text-align: center;" src="img/webdav/iis/13.gif"></p>

<br />

You can close out of the Computer Management window and go back to **IIS**.

<br />

#### WebDAV Authoring

Now that you have created a new user and group assignment from the [previous step](#create-user--assign-group); it's time to tell WebDAV how permissions should work.

- Go back to the home screen of IIS
- In the left-side **Connections** panel, locate **Default Website** and select it
- In the middle of the interface, find and double-click **WebDAV Authoring Rules**

<br />

<p align="center"><img style="width: 70%;text-align: center;" src="img/webdav/iis/14.png"></p>

<br />

- Click **Enable WebDAV** under the **Actions** section on the right column

<br />

<p align="center"><img style="width: 70%;text-align: center;" src="img/webdav/iis/15.png"></p>

<br />

- Click **Add Authoring Rule** under the **Actions** section on the right side
- Select **`All Content`** under **Allow access to**
- Select **`All Users`** under **Allow access to this content to**
- Enable the permissions **`Read`** and **`Write`**
- Click **OK** to save

<br />

<p align="center"><img style="width: 70%;text-align: center;" src="img/webdav/iis/16.png"></p>

<br />

#### Restart WebDAV

The last step is to restart WebDAV.

- Go back to the home screen of IIS
- In the left-side **Connections** panel, locate **Default Website** and select it
- On the far right side under **Manage Website**, click **`Restart`**

<br />

<p align="center"><img style="width: 70%;text-align: center;" src="img/webdav/iis/17.png"></p>

<br />

The basics of your new IIS hosted WebDAV server are complete and you should be able to access the index of the server by opening your browser and going to:

```
https://localhost:8443
```

<br />

Bare in mind that you may decide to change a few of the settings we've configured above, including your SSL certificate within the **[Create Bindings](#create-bindings)** section, or you may choose to restrict access to certain users as explained in the section **[WebDAV Authoring](#webdav-authoring)**. Play with the settings, and see what fits best for your setup.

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
The following examples can be used with Traefik. Pick one of the following methods, either utilizing a dynamic config, or **`📄 docker-compose.yml`** labels; do NOT pick both.

<br />

> [!WARNING]
> If you are not hosting WebDAV via a docker container, then you should pick the [dynamic config](#method-dynamic).

<br />

#### Method: Dynamic

The **dynamic configuration** method requires you to have created a dynamic config file, as well as specified a valid provider to load this file.

<br />

Open your Traefik's static configuration file **`📄 static.yml`** and add the following:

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
- File _(which defines our **`📄 dynamic.yml`** file)_

<br />

Also in your **`📄 static.yml`**, you must define your **entrypoints**. In our example, we will create two:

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

Save your static file. Next, create a **`📄 static.yml`** and add the following:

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

> [!WARNING]
> In the example CORS header rules above **`webdav-cors`**, we list each permission individually. One on each line.
> 
> If you decide to use `accessControlAllowHeaders: '*'`, instead of listing each header name like the example above, you MUST define the `authorization` header additionally. The `authorization` header is **not** covered or included in the wildcard `*`
>
> ```yml
> accessControlAllowHeaders:
>    - '*'
>    - 'authorization'
> ```
>
> Failure to do this will result in a `401 (unauthorized)` error.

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

The final step is setting up our **dynamic config** is to locate and open your Traefik **`📄 docker-compose.yml`**. We need to add one additional mounted volume which leads directly to our new dynamic file.

```yml
    traefik:
        container_name: traefik
        image: traefik:latest
        restart: unless-stopped
        volumes:
            - /var/run/docker.sock:/var/run/docker.sock:ro
            - /etc/localtime:/etc/localtime:ro
            - ./config/traefik.yml:/etc/traefik/traefik.yml:ro
            - ./config/dynamic.yml:/etc/traefik/dynamic.yml:ro
```

<br />

You must ensure you add a new volume like shown below:

```yml
/config/dynamic.yml:/etc/traefik/dynamic.yml:ro
```

<br />

On your host machine, make sure you place the **`📄dynamic.yml`** file in a sub-folder called **`📁 config`**, which should be inside the same folder where your Traefik's **`📄 docker-compose.yml`** file is. If you want to change this location, ensure you change the mounted volume path above.

For our example, we are using the following structure:

```
📁 traefik
   📄 docker-compose.yml          traefik container docker compose file
   📄 .env                        env variables (optional)
   📁 config
      📄 static.yml               static config
      📄 dynamic.yml              dynamic config
```

<br />

If you have completed the steps above and set up a Traefik **[dynamic config file](#method-dynamic)**, you can **[skip](#final-notes)** the instructions below for setting WebDAV up using Traefik **[labels](#method-labels)**. You should not use both, as they will conflict.

<br />

> [!WARNING]
> If you are setting up a Traefik dynamic file for the first time using this guide; you **must** give your Traefik instance a restart so that it can mount your new volume and load the file providers you defined in your **`📄 static.yml`**.
>
> Any future changes to your **`📄dynamic.yml`** file do not require a restart.
>
> ```shell
> cd /path/to/traefik/folder
> docker compose down && docker compose up -d
> ```

<br />

#### Method: Labels

The alternative to using Traefik's **[dynamic config file](#method-dynamic)**, is to use hard-coded labels inside your **`📄 docker-compose.yml`**. The downside to using labels over a dynamic config is that if you change your values later, you must restart Traefik. 

Whereas with a **[dynamic config](#method-dynamic)**, you can make changes to the config file, and changes are hot loaded automatically without a need to restart Traefik for those changes to take affect.

Open your webdav container's **`📄 docker-compose.yml`** and add the following:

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

#### Final Notes

At this point, you should have Traefik configured to properly route your instance of WebDAV when you access the configured `webdav.domain.lan`.

If you have the [Traefik dashboard](https://doc.traefik.io/traefik/operations/dashboard/) enabled in your **`📄 static.yml`** file, you can access the Traefik dashboard and check for any errors that may appear in your routers. The following image is an example of a properly configured setup which includes WebDAV, Traefik, Keeweb, and our redirect routers:

<br />

<p align="center"><img style="width: 85%;text-align: center;" src="img/webdav/traefik/01.png"></p>

<br />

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

## Secure your WebDAV server

Keep in mind that your WebDAV server will be exposed to Internet, if you would like to expose KeeWeb together with it.  

To hide it, you can for example proxy requests to your internal WebDAV host and then point KeeWeb to the proxied address.

<br />

### Traefik

If using the [Traefik](#traefik) reverse proxy instructions above, you will want to lock down your WebDAV server. For this, we will utilize Traefik **middleware**.

There are two options below, pick the option depending on your setup.

- [Users who do NOT have Cloudflare behind their domain](#non-cloudflare-users)
- [Users who DO have Cloudflare behind their domain](#cloudflare-users)

<br />

#### Non-Cloudflare Users
Open your **`📄 dynamic.yml` and add the following:

```yml
        whitelist:
            ipAllowList:
                sourceRange:
                    - "XX.XX.XX.XX"
                ipStrategy:
                    depth: 0
```

<br />

Change `XX.XX.XX.XX` to the IP address you will be using to access your WebDAV server. You can add as many IPs as you want to whitelist. It also accepts blocks of IPs with the format `XX.XX.XX.XX/32`.

<br />

#### Cloudflare Users

If your website is behind Cloudflare's proxy service, you need to modify your whitelist so that you can automatically allow Cloudflare's IP addresses through. This means your whitelist middleware will look a bit different.

In the example below, we will add forwardedHeaders -> trustedIPs and add all of Cloudflare's IPs to the list which are available here:

- https://cloudflare.com/ips/

```yml
        whitelist:
            ipAllowList:
                sourceRange:
                    - "XX.XX.XX.XX"

                ipStrategy:
                    excludedIPs:
                        # Cloudflare IP List
                        # These will be ignored and the next IP in line will be checked
                        - "103.21.244.0/22"
                        - "103.22.200.0/22"
                        - "103.31.4.0/22"
                        - "104.16.0.0/13"
                        - "104.24.0.0/14"
                        - "108.162.192.0/18"
                        - "131.0.72.0/22"
                        - "141.101.64.0/18"
                        - "162.158.0.0/15"
                        - "172.64.0.0/13"
                        - "173.245.48.0/20"
                        - "188.114.96.0/20"
                        - "190.93.240.0/20"
                        - "197.234.240.0/22"
                        - "198.41.128.0/17"
                        - "10.11.0.0/16"
                        - "2400:cb00::/32"
                        - "2606:4700::/32"
                        - "2803:f800::/32"
                        - "2405:b500::/32"
                        - "2405:8100::/32"
                        - "2a06:98c0::/29"
                        - "2c0f:f248::/32"
```

<br />

#### Applying Whitelist Middleware

Once you have created your whitelist middleware, it's time to apply it. Depending on how you have set up Traefik, pick one of the two options below; do **NOT** use both.

- [Method: Dynamic Config](#method-dynamic-config)
- [Method: Labels](#method-labels-1)

<br />

##### Method: Dynamic Config

If you configured WebDAV and Traefik utilizing the **`📄 dynamic.yml`** file, add the `whitelist@file` **middleware** to your `webdav-https` router within your dynamic file:

```yml
    routers:
        webdav-https:
            service: "webdav"
            rule: "Host(`webdav.localhost`) || Host(`webdav.{{ env "SERVER_DOMAIN" }}`)"
            entryPoints:
                - https
            middlewares:
                - webdav-cors
                - whitelist@file
```

<br />

Save the file, and you should now have a whitelist restriction in place for connections attempting to access your WebDAV server.

After you're finished, check out the section **[Additional Security Measures](#additional-security-measures)**.

<br />

##### Method: Labels

For users who used the [Labels method](#method-labels) to set up WebDAV and Traefik, add a new **middleware** to `traefik.http.routers.webdav-https`. 

We are adding ours to the very last line of the example below:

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
            - traefik.http.routers.webdav-https.middlewares=whitelist@file
```

<br />

Ensure you give Traefik and your WebDAV containers a restart. Afterward, you should now be filtering IP addresses that attempt to access your WebDAV server.

After you're finished, check out the section **[Additional Security Measures](#additional-security-measures)**.

<br />

### Additional Security Measures

The guides above are just a few ways to restrict traffic, but there are many more ways.

- [ConfigServer Firewall](https://github.com/Aetherinox/csf-firewall/)
- [Geographical Blacklists / Whitelists](https://docs.nginx.com/nginx/admin-guide/security-controls/controlling-access-by-geoip/)
- [Iptable rules](https://linux.die.net/man/8/iptables)
- [Portmaster](https://safing.io/)
- [Traefik Geographical Blocking Middleware](https://github.com/PascalMinder/geoblock)
- [UFW Firewall](https://www.digitalocean.com/community/tutorials/how-to-set-up-a-firewall-with-ufw-on-ubuntu)