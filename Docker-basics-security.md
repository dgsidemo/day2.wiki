:warning: WIP   
Docker Security
=============================

## 1 Inspect Docker related security information

### 1.1 What are the SELinux file context labels for Docker process group?

```bash
$ sudo semanage fcontext --list | grep docker
/etc/docker(/.*)?                                  all files          system_u:object_r:container_config_t:s0
/usr/bin/docker.*                                  regular file       system_u:object_r:container_runtime_exec_t:s0
/var/lib/docker(/.*)?                              all files          system_u:object_r:container_var_lib_t:s0
/var/run/docker(/.*)?                              all files          system_u:object_r:container_var_run_t:s0
/usr/lib/docker/[^/]*plugin                        regular file       system_u:object_r:container_runtime_exec_t:s0
/var/lib/docker/.*/config\.env                     all files          system_u:object_r:container_share_t:s0
/etc/docker-latest(/.*)?                           all files          system_u:object_r:container_config_t:s0
/etc/docker/certs\.d(/.*)?                         all files          system_u:object_r:cert_t:s0
/var/lib/docker/vfs(/.*)?                          all files          system_u:object_r:svirt_sandbox_file_t:s0
/usr/libexec/docker/.*                             regular file       system_u:object_r:container_runtime_exec_t:s0
/var/lib/docker/init(/.*)?                         all files          system_u:object_r:container_share_t:s0
/var/lib/docker-latest(/.*)?                       all files          system_u:object_r:container_var_lib_t:s0
/var/run/docker-client(/.*)?                       all files          system_u:object_r:container_var_run_t:s0
/var/lib/docker/overlay(/.*)?                      all files          system_u:object_r:container_share_t:s0
/var/run/docker/plugins(/.*)?                      all files          system_u:object_r:container_plugin_var_run_t:s0
/var/lib/docker-latest/.*/config\.env              all files          system_u:object_r:container_share_t:s0
/var/lib/docker/overlay2(/.*)?                     all files          system_u:object_r:container_share_t:s0
/usr/libexec/docker/docker.*                       regular file       system_u:object_r:container_runtime_exec_t:s0
/var/lib/docker-latest/init(/.*)?                  all files          system_u:object_r:container_share_t:s0
/var/lib/docker/containers/.*/hosts                all files          system_u:object_r:container_share_t:s0
/var/lib/docker/containers/.*/.*\.log              all files          system_u:object_r:container_log_t:s0
/var/lib/docker/containers/.*/hostname             all files          system_u:object_r:container_share_t:s0
/usr/lib/systemd/system/docker.*                   regular file       system_u:object_r:container_unit_file_t:s0
/var/lib/docker-latest/overlay(/.*)?               all files          system_u:object_r:container_share_t:s0
/var/lib/docker-latest/overlay2(/.*)?              all files          system_u:object_r:container_share_t:s0
/var/lib/docker-latest/containers/.*/hosts         all files          system_u:object_r:container_share_t:s0
/var/lib/docker-latest/containers/.*/.*\.log       all files          system_u:object_r:container_log_t:s0
/var/lib/docker-latest/containers/.*/hostname      all files          system_u:object_r:container_share_t:s0
/root/\.docker                                     all files          system_u:object_r:container_home_t:s0
/var/run/docker\.pid                               regular file       system_u:object_r:container_var_run_t:s0
/var/run/docker\.sock                              socket             system_u:object_r:container_var_run_t:s0
/usr/bin/docker-latest                             regular file       system_u:object_r:container_runtime_exec_t:s0
/usr/bin/docker-current                            regular file       system_u:object_r:container_runtime_exec_t:s0
/usr/bin/docker-novolume-plugin                    regular file       system_u:object_r:container_auth_exec_t:s0
/usr/lib/docker/docker-novolume-plugin             regular file       system_u:object_r:container_auth_exec_t:s0
```
