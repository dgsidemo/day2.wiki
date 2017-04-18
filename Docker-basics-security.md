Docker Security
=============================

# 1 Recap of the Docker security modules ([Reference](https://www.slideshare.net/Docker/practical-container-security-by-mrunal-patel-and-thomas-cameron-red-hat))

1. Linux kernel namespaces
2. Linux Control Groups (cgroups)
3. Linux capabilities (libcap)
4. Linux security mechanisms like AppArmor or SELinux
5. Docker daemon

---

## 1.1 Linux Kernel Namespaces

Namespaces are just a way to make a global resource appear to be unique and isolated

The namespaces that the Linux kernel can manage are:

* Mount namespaces
  * Mount namespaces allow a container to “think” that a directory which is actually
    mounted from the host OS is exclusively the container's.

---

* PID namespaces
  * PID namespaces let the container think it's a new instance of the OS   
    When you start a container on a host, it will get a new process ID   
    PID namespaces enable the container to “see” the PIDs inside the container as unique,
    as if the container were its own instance of an OS

---

* UTS namespaces
  * UTS (UNIX Timesharing System) namespaces let the container “think” it's a separate OS,
    with its own hostname and domain name:

---

* Network namespaces
  * Network namespaces allow a container to have its own IP address, independent of that of the host   
    These addresses are not available from outside of the host, this is private networking similar
    to that of virtualization   
    The Docker service sets up an `iptables masquerading` rule so that the container can get to the
    rest of the Internet

---

* IPC namespaces
  * IPC namespaces do the same thing with inter-process communications   
    My container has no IPCs mapped, but my host has many

---

* User namespaces
  * When you start a container, assuming you've added your user to the docker group,
    you start it as your user account
    Start the container as `user00`
    Once the container is started, my user inside the container is root
    This is an example of user namespaces
  * To use user namespace, Docker daemon needs to be started with
    ```
    “–userns-remap=username/uid:groupname/gid”
    ```

---

## 1.2 Control Groups

This allows us to put various system resources into a group, and apply limits to it,
like how much disk IO, CPU use, memory use, network use, namespaces, and so on   
In the case of containers, the resources are those assigned to that container

This ensures that, even if a container is compromised (or just spins out of control), there are limits in place which minimizes the risk of that misbehaved container impacting the host or other containers

Limit

* CPU
* Memory
* IO

---

## 1.3 Linux Kernel Capabilities

The root user historically had the ability to do anything, once authenticated. Linux capabilities is a set of fine grained controls which allow services or even users with root equivalence to be limited in their scope

All capabilities can be seen in

    /usr/include/linux/capability.h

Examples of capabilities are

* setuid
* setgid
* socket access
* set time

It also allows non-root users to be granted extra privileges. A regular user, for instance, could be granted the `net_bind_service` capability and they could bind a service to a privileged port (below 1024)

By default, Docker disallows many root capabilities, including the ability to modify logs, change networking, modify kernel memory, and the catch-all CAP_SYS_ADMIN

Examples are

* insert/remove kernel modules
* system clock manipulation

---

## 1.4 SELinux

Security Enhanced Linux (SELinux) is a mandatory access control system. Processes, files, memory, network interfaces, and so on are labeled, and there is a policy which is administratively set and fixed

That policy will determine how processes can interact with files, each other, network ports, and the like

If the foo process, running in the `foo_t` context tries to access, for instance, the directory `/home/user00`, with the label `user_home_dir_t`, even if the permissions are wide open, the policy will stop that access

SELinux labels are stored as extended attributes on the filesystem, or in memory

SELinux labels are stored in the format:

    selinux_user:selinux_role:selinux_type:mls:mcs

So for the mythical “foo” service, the full syntax for the label of the running process might be:

    user_u:object_r:foo_t:s0:c0

On a standalone system running Docker, all of the containers run in the same context by default

In Red Hat's OpenShift, this is not the case

Each Openshift container runs in its own context, with labels like:

    staff_u:system_r:openshift_t:s0:c0,c1
    staff_u:system_r:openshift_t:s0:c2,c3
    staff_u:system_r:openshift_t:s0:c4,c5

So, even if someone were to gain access to the docker container process on the host, SELinux would prevent them from being able to access other containers, or the host

## 1.5 Inspect Docker related security information

### 1.5.1 What are the SELinux file context labels for Docker process group?

```bash
$ sudo semanage fcontext --list | sort | grep docker
```

| SELinux File Context                           | File Type        |  Label                                            |
| ---                                            | :---:            | ---                                               |
| /etc/docker/certs\.d(/.*)?                     | all files     | system_u:object_r:cert_t:s0 |
| /etc/docker-latest(/.*)?                       | all files     | system_u:object_r:container_config_t:s0 |
| /root/\.docker                                 | all files     | system_u:object_r:container_home_t:s0 |
| /usr/bin/docker-current                        | regular file  | system_u:object_r:container_runtime_exec_t:s0 |
| /usr/bin/docker-latest                         | regular file  | system_u:object_r:container_runtime_exec_t:s0 |
| /usr/bin/docker-novolume-plugin                | regular file  | system_u:object_r:container_auth_exec_t:s0 |
| /usr/bin/docker.*                              | regular file  | system_u:object_r:container_runtime_exec_t:s0 |
| /usr/lib/docker/docker-novolume-plugin         | regular file  | system_u:object_r:container_auth_exec_t:s0 |
| /usr/lib/docker/[^/]*plugin                    | regular file  | system_u:object_r:container_runtime_exec_t:s0 |
| /usr/libexec/docker/docker.*                   | regular file  | system_u:object_r:container_runtime_exec_t:s0 |
| /usr/libexec/docker/.*                         | regular file  | system_u:object_r:container_runtime_exec_t:s0 |
| /usr/lib/systemd/system/docker.*               | regular file  | system_u:object_r:container_unit_file_t:s0 |
| /var/lib/docker(/.*)?                          | all files     | system_u:object_r:container_var_lib_t:s0 |
| /var/lib/docker/.*/config\.env                 | all files     | system_u:object_r:container_share_t:s0 |
| /var/lib/docker/containers/.*/hostname         | all files     | system_u:object_r:container_share_t:s0 |
| /var/lib/docker/containers/.*/hosts            | all files     | system_u:object_r:container_share_t:s0 |
| /var/lib/docker/containers/.*/.*\.log          | all files     | system_u:object_r:container_log_t:s0 |
| /var/lib/docker/init(/.*)?                     | all files     | system_u:object_r:container_share_t:s0 | 
| /var/lib/docker-latest(/.*)?                   | all files     | system_u:object_r:container_var_lib_t:s0 |
| /var/lib/docker-latest/.*/config\.env          | all files     | system_u:object_r:container_share_t:s0 |
| /var/lib/docker-latest/containers/.*/hostname  | all files     | system_u:object_r:container_share_t:s0 |
| /var/lib/docker-latest/containers/.*/hosts     | all files     | system_u:object_r:container_share_t:s0 |
| /var/lib/docker-latest/containers/.*/.*\.log   | all files     | system_u:object_r:container_log_t:s0 |
| /var/lib/docker-latest/init(/.*)?              | all files     | system_u:object_r:container_share_t:s0 | 
| /var/lib/docker-latest/overlay2(/.*)?          | all files     | system_u:object_r:container_share_t:s0 |
| /var/lib/docker-latest/overlay(/.*)?           | all files     | system_u:object_r:container_share_t:s0 |
| /var/lib/docker/overlay2(/.*)?                 | all files     | system_u:object_r:container_share_t:s0 |
| /var/lib/docker/overlay(/.*)?                  | all files     | system_u:object_r:container_share_t:s0 |
| /var/lib/docker/vfs(/.*)?                      | all files     | system_u:object_r:svirt_sandbox_file_t:s0 |
| /var/run/docker(/.*)?                          | all files     | system_u:object_r:container_var_run_t:s0 |
| /var/run/docker-client(/.*)?                   | all files     | system_u:object_r:container_var_run_t:s0 |
| /var/run/docker\.pid                           | regular file  | system_u:object_r:container_var_run_t:s0 |
| /var/run/docker/plugins(/.*)?                  | all files     | system_u:object_r:container_plugin_var_run_t:s0 |
| /var/run/docker\.sock                          | socket        | system_u:object_r:container_var_run_t:s0 |

## 3.2 Example of the SELinux customization for Docker private registry

```bash
$ chcon -Rt svirt_sandbox_file_t /data/certs
$ chcon -Rt svirt_sandbox_file_t /data/auth/
$ chcon -Rt svirt_sandbox_file_t /data/registry
```
:asterisk: `chcon` - change file security context

---

## 1.5 Docker daemon access

Docker engine runs as a daemon and by default listens on the Unix socket

    unix:///var/run/docker.sock

For accessing Docker engine remotely, “http” or “https” using TLS can be used

* :exclamation: `http` is not advised to be used for security reasons
* :+1: `https with TLS` provides confidentiality, authentication as well as integrity

Certificates can be used to establish identity of client and server

For testing purposes, Certificates can be generated using Openssl

For commercial purposes, certificates can be purchased from sources like CA.

---

# 2 Recommendations

* Only allow trusted users to run docker   
  The Docker documentation recommends that you add users to the docker group so they can run docker commands   
  With this flexibility comes risk   
  Make sure you only delegate this ability to trusted users   
  Remember that they can mount the host filesystem in their container with root privileges!

* If you are using the REST API to manage your host(s),
  make sure you do not have vulnerabilities exposed   
  Ensure you have strong authentication.

* Use SSL if you are going to expose the REST API over http   
  Don't expose it except to secured networks or VPN

---

* Do:
  * Have a process in place to update your containers   
    Follow it
  * Run services in the containers with the lowest privilege possible   
    Drop root privileges as soon as you can.
  * Mount file-systems from the host read-only wherever possible
  * Treat root inside the container just like you would on the host
  * Watch your logs

---

* **:exclamation:DON'T**:
  * Download any old container you find on the Internet
  * Run SSH inside the container
    * `docker exec` can be used to ssh to Container
  * Run with root privileges
  * Disable SELinux
  * Roll your own containers once, and never maintain them
  * Run production containers on unsupported platforms

---

* Have separate containers for each micro-service keeping Container image size small
* Use only signed Container images
* Keep OS secure with regular updates
* Using Container optimized OS is an option here since they provide automatic pushed update
* Store root keys, passphrase in a safe place and not expose in Dockerfile   
  * Docker has plans to manage keys with Docker data-center
* Use Docker official images   
  * These images are curated by Docker so that the highest quality and security
  is maintained for the official images
* Use Container security scanning to check for vulnerabilities
* Use TLS for remote Docker daemon access

---

# 3 Signing of Docker images

Container images needs to be signed so that the client knows that image is coming from a trusted source and that it is not tampered with   
Content publisher takes care of signing Container image and pushing it into the registry

The Docker content trust is an implementation of the Notary open source project

The Notary open source project is based on The Update Framework (TUF) project

When content trust is enabled, we can pull only signed images.

When content trust is not enabled, both signed and unsigned images can be pulled.

Docker content trust is enabled with

    export DOCKER_CONTENT_TRUST=1

When the publisher pushes the image for the first time using docker push,
there is a need to enter a passphrase for the root key

```bash
$ docker push docker.io/<username>/otherimage:latest
The push refers to a repository [docker.io/<username>/otherimage] (len: 1)
a9539b34a6ab: Image successfully pushed
b3dbab3810fc: Image successfully pushed
latest: digest: sha256:d2ba1e603661a59940bfad7072eba698b79a8b20ccbb4e3bfb6f9e367ea43939 size: 3346
Signing and pushing trust metadata
Enter key passphrase for root key with id a1d96fb:
Enter passphrase for new repository key with id docker.io/<username>/otherimage (bb045e3):
Repeat passphrase for new repository key with id docker.io/<username>/otherimage (bb045e3):
Finished initializing "docker.io/<username>/otherimage"
```

When pushing new image or new image version, publisher needs to enter passphrase for repository key

Docker has also added support for hardware keys using `Yubikey`

Keys should be saved safely and backups should be taken. 

## Docker Content Trust ([URL](https://docs.docker.com/engine/security/trust/content_trust/#image-tags-and-content-trust))

![](https://docs.docker.com/engine/security/trust/images/tag_signing.png)

---

![](https://docs.docker.com/engine/security/trust/images/trust_view.png)

---

![](https://docs.docker.com/engine/security/trust/images/trust_components.png)

---

![](https://cdn.rawgit.com/docker/notary/27469f01fe244bdf70f34219616657b336724bc3/docs/images/metadata-sequence.svg)

## References

* Look at Notary:
    * [URL](github.com/docker/notary)
* Read the Docker Content Trust docs:
    * [URL](docs.docker.com/engine/security/trust/content_trust)
* Read the spec:
    * [URL](github.com/theupdateframework/tuf)
* Docker Security documentation
  * [URL](https://docs.docker.com/engine/security/security/) 
* Container namespaces
  * [URL](http://crosbymichael.com/creating-containers-part-1.html) 
* Docker Security article series
  * [URL](https://opensource.com/business/15/3/docker-security-tuning) 
* Docker Security blog series
  * [URL](https://sreeninet.wordpress.com/2016/03/06/docker-security-part-1overview/)
* Docker Security scan
  * [URL](https://blog.docker.com/2016/05/docker-security-scanning/)
* Authorization plugin
  * [URL](https://www.twistlock.com/2016/02/18/docker-authz-plugins-twistlocks-contribution-to-the-docker-community/)
* Docker talk LinuxCon 2016
    * [Slides](DockeLinuxCon2016.pdf)
