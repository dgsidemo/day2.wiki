Docker Volumes
==============

You will re-use the container for Apache HTTPD and we customozie the web content

```bash
$ mkdir project
$ cd project
$ mkdir www
$ cd www
$ touch index.html
```

Now you locate the HTML content on the Docker image filesystem

```bash
$ sudo docker run --rm -it docker.io/httpd ls -al htdocs
total 4
drwxr-sr-x.  2 root     www-data  24 Mar 21 20:50 .
drwxr-sr-x. 12 www-data www-data 139 Mar 21 20:50 ..
-rw-r--r--.  1      501 staff     45 Jun 11  2007 index.html
```

Go and grab the Docker image file into local copy

```bash
$ sudo docker run --rm -it docker.io/httpd cat htdocs/index.html > index.html

$ ls -al
total 4
drwxrwxr-x. 2 user00 user00 24 Apr 19 09:48 .
drwxrwxr-x. 3 user00 user00 17 Apr 19 09:47 ..
-rw-rw-r--. 1 user00 user00 46 Apr 19 09:49 index.html

$ cat index.html
```
```html
<html><body><h1>It works!</h1></body></html>
```

Let's update the content of `index.html`

```bash
$ cat << EOF > index.html
<!DOCTYPE html PUBLIC "-//W3C//DTD HTML 3.2//EN">
<html>
<head>
<meta name="generator" content=
"tidyp for Linux (v1.02), see www.w3.org">
<title>DGSI Hello World!</title>
</head>
<body>
Hello World from Etat de Geneve!
</body>
</html>
EOF

$ cat index.html
```

```html
<!DOCTYPE html PUBLIC "-//W3C//DTD HTML 3.2//EN">
<html>
<head>
<meta name="generator" content=
"tidyp for Linux (v1.02), see www.w3.org">
<title>DGSI Hello World!</title>
</head>
<body>
Hello World from Etat de Geneve!
</body>
</html>
```

```bash
$ cd ..
$ ls
www
```

Let's start the container with the new web content and get its IP address by inspecting Docker default bridge

```bash
$ sudo docker run -d -v `pwd`/www/:/usr/local/apache2/htdocs/ docker.io/httpd
ddf130f519536c2163faca7e054e5715e0e1c1b89a4e8e1a7e89026b3f8d552a

$ sudo docker network inspect --format='{{json .Containers}}' bridge | \
       json_reformat
```

```json
{
    "ddf130f519536c2163faca7e054e5715e0e1c1b89a4e8e1a7e89026b3f8d552a": {
        "Name": "romantic_bohr",
        "EndpointID": "2a11701890e52de5d3f7009d7f756ad58faa59c733bdfa0e00cdacbdd5ab51dd",
        "MacAddress": "02:42:ac:11:00:03",
        "IPv4Address": "172.17.0.3/16",
        "IPv6Address": ""
    }
}
```

Let's test if we can see the new web content

```bash
$ curl 172.17.0.3
```

```html
<!DOCTYPE HTML PUBLIC "-//IETF//DTD HTML 2.0//EN">
<html><head>
<title>403 Forbidden</title>
</head><body>
<h1>Forbidden</h1>
<p>You don't have permission to access /
on this server.<br />
</p>
</body>
</html>
```

Let's try with local user as the directory belongs to local user00

```bash
$ id
uid=1000(user00) gid=1000(user00)
groups=1000(user00),992(dockerroot)
context=unconfined_u:unconfined_r:unconfined_t:s0-s0:c0.c1023

$ sudo docker run -d \
       -v `pwd`/www/:/usr/local/apache2/htdocs/ \
       --user 1000:1000 \
       docker.io/httpd
62bdd1bff7035949c21867b7b8721c0dd054b89ca84ded5e03cf27bcf1913f4c

$ sudo docker ps
CONTAINER ID IMAGE           COMMAND            CREATED            STATUS            PORTS  NAMES
ddf130f51953 docker.io/httpd "httpd-foreground" About a minute ago Up About a minute 80/tcp romantic_bohr
```

:exclamation: Where is the second container???

```bash
$ sudo docker logs 62bdd1bff7035949c21867b7b8721c0dd054b89ca84ded5e03cf27bcf1913f4c
AH00558: httpd: Could not reliably determine the server's fully qualified domain name, using 172.17.0.4. Set the 'ServerName' directive globally to suppress this message
(13)Permission denied: AH00072: make_sock: could not bind to address [::]:80
(13)Permission denied: AH00072: make_sock: could not bind to address 0.0.0.0:80
no listening sockets available, shutting down
AH00015: Unable to open logs
```

Oooops, not enough capabilities to run correctly

Let's check what was the issue with the `curl` before on the first container

```bash
$ sudo docker logs ddf130f51953
AH00558: httpd: Could not reliably determine the server's fully qualified domain name, using 172.17.0.3. Set the 'ServerName' directive globally to suppress this message
AH00558: httpd: Could not reliably determine the server's fully qualified domain name, using 172.17.0.3. Set the 'ServerName' directive globally to suppress this message
[Wed Apr 19 10:00:43.739258 2017] [mpm_event:notice] [pid 1:tid 140012923856768] AH00489: Apache/2.4.25 (Unix) configured -- resuming normal operations
[Wed Apr 19 10:00:43.739434 2017] [core:notice] [pid 1:tid 140012923856768] AH00094: Command line: 'httpd -D FOREGROUND'
172.17.0.1 - - [19/Apr/2017:10:01:17 +0000] "GET / HTTP/1.1" 403 209
[Wed Apr 19 10:01:17.489394 2017] [core:error] [pid 9:tid 140012836128512] (13)Permission denied: [client 172.17.0.1:35176] AH00035: access to /index.html denied (filesystem path '/usr/local/apache2/htdocs/index.html') because search permissions are missing on a component of the path
```

No access! Let's fix it!

```bash
$ ls -al
total 0
drwxrwxr-x. 3 user00 user00  17 Apr 19 09:47 .
drwx------. 9 user00 user00 262 Apr 19 09:58 ..
drwxrwxr-x. 2 user00 user00  24 Apr 19 09:58 www


$ chmod -R 777 www

$ ls -al
total 0
drwxrwxr-x. 3 user00 user00  17 Apr 19 09:47 .
drwx------. 9 user00 user00 262 Apr 19 09:58 ..
drwxrwxrwx. 2 user00 user00  24 Apr 19 09:58 www
```

It is all allowed for everyone now! Not cool but let's see if it fixed the issue

```bash
$ curl 172.17.0.3
```

```html
<!DOCTYPE HTML PUBLIC "-//IETF//DTD HTML 2.0//EN">
<html><head>
<title>403 Forbidden</title>
</head><body>
<h1>Forbidden</h1>
<p>You don't have permission to access /
on this server.<br />
</p>
</body></html>
```

No change!!!???

```bash
$ sudo docker logs ddf130f51953
AH00558: httpd: Could not reliably determine the server's fully qualified domain name, using 172.17.0.3. Set the 'ServerName' directive globally to suppress this message
AH00558: httpd: Could not reliably determine the server's fully qualified domain name, using 172.17.0.3. Set the 'ServerName' directive globally to suppress this message
[Wed Apr 19 10:00:43.739258 2017] [mpm_event:notice] [pid 1:tid 140012923856768] AH00489: Apache/2.4.25 (Unix) configured -- resuming normal operations
[Wed Apr 19 10:00:43.739434 2017] [core:notice] [pid 1:tid 140012923856768] AH00094: Command line: 'httpd -D FOREGROUND'
172.17.0.1 - - [19/Apr/2017:10:01:17 +0000] "GET / HTTP/1.1" 403 209
[Wed Apr 19 10:01:17.489394 2017] [core:error] [pid 9:tid 140012836128512] (13)Permission denied: [client 172.17.0.1:35176] AH00035: access to /index.html denied (filesystem path '/usr/local/apache2/htdocs/index.html') because search permissions are missing on a component of the path
[Wed Apr 19 10:03:11.851928 2017] [core:error] [pid 9:tid 140012819343104] (13)Permission denied: [client 172.17.0.1:35218] AH00035: access to /index.html denied (filesystem path '/usr/local/apache2/htdocs/index.html') because search permissions are missing on a component of the path
172.17.0.1 - - [19/Apr/2017:10:03:11 +0000] "GET / HTTP/1.1" 403 209
```

OK! Did we play nice with SELinux? Oooops, see above the output from the `id` command

```bash
$ id
uid=1000(user00) gid=1000(user00)
groups=1000(user00),992(dockerroot)
context=unconfined_u:unconfined_r:unconfined_t:s0-s0:c0.c1023
```

OK! `unconfined_t` SELinux file context!

Let's fix it!

```bash
$ chcon -Rt svirt_sandbox_file_t www

$ curl 172.17.0.3
```

```html
<!DOCTYPE html PUBLIC "-//W3C//DTD HTML 3.2//EN">
<html>
<head>
<meta name="generator" content=
"tidyp for Linux (v1.02), see www.w3.org">
<title>DGSI Hello World!</title>
</head>
<body>
Hello World from Etat de Geneve!
</body>
</html>
```

# References

[Manage data in containers](https://docs.docker.com/engine/tutorials/dockervolumes/)

[Handling Permissions With Docker Volumes](https://denibertovic.com/posts/handling-permissions-with-docker-volumes/)


**TA DAAAAAA!**

:+1:
