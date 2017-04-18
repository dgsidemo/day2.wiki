Docker Security
=============================

# 1 

# Signing of Docker images

## Docker Content Trust ([URL](https://docs.docker.com/engine/security/trust/content_trust/#image-tags-and-content-trust))

![](https://docs.docker.com/engine/security/trust/images/tag_signing.png)

---

![](https://docs.docker.com/engine/security/trust/images/trust_view.png)

---

![](https://docs.docker.com/engine/security/trust/images/trust_components.png)

---

![](https://cdn.rawgit.com/docker/notary/27469f01fe244bdf70f34219616657b336724bc3/docs/images/metadata-sequence.svg)

## 3 Inspect Docker related security information

### 3.1 What are the SELinux file context labels for Docker process group?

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


## References

* Look at Notary:
    * github.com/docker/notary
* Read the Docker Content Trust docs:
    * docs.docker.com/engine/security/trust/content_trust/
* Read the spec:
    * github.com/theupdateframework/tuf/ (docs/tuf-spec.txt)
* Docker talk LinuxCon 2016
    * [Slides](DockeLinuxCon2016.pdf)