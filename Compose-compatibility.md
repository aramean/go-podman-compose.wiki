Podman Compose is defined by the [Compose Specification](https://compose-spec.io/). \
The following specifications below define a unified 2.x and 3.x file format, whose properties are inherited from both formats.

#### [Service configuration reference](https://docs.docker.com/compose/compose-file/compose-file-v2/#service-configuration-reference)
- [x] blkio_config
  - [x] device_read_bps
  - [x] device_write_bps
  - [x] device_read_iops
  - [x] device_write_iops
  - [x] weight
  - [x] weight_device
- [ ] build
  - [ ] context
  - [ ] dockerfile
  - [ ] args
  - [ ] cache_from
  - [x] extra_hosts
  - [ ] isolation
  - [ ] labels
  - [ ] network
  - [ ] shm-size
  - [ ] target
- [x] cap_add
- [x] cap_drop
- [x] cgroup_parent
- [ ] command
- [x] container_name
- [x] cpu_rt_runtime
- [x] cpu_rt_period
- [ ] device_cgroup_rules
- [x] devices
- [ ] depends_on
- [x] dns
- [x] dns_opt
- [x] dns_search
- [x] entrypoint
- [x] env_file
- [x] environment
- [x] expose
- [ ] extends
- [ ] external_links
- [x] extra_hosts
- [ ] group_add
- [x] healthcheck
  - [x] test
  - [x] interval
  - [x] timeout
  - [x] retries
  - [x] start_period
- [x] image
- [x] init
- [ ] isolation
- [x] labels
- [ ] links
- [ ] logging
- [ ] network_mode
- [ ] networks
  - [ ] aliases
  - [ ] ipv4_address
  - [ ] ipv6_address
  - [ ] link_local_ips
  - [ ] priority
- [x] pid
- [x] pids_limit
- [x] platform
- [x] ports
  - [ ] Short syntax
  - [ ] Long syntax
- [ ] runtime
- [ ] scale
- [ ] secrets
  - [ ] Short syntax
  - [ ] Long syntax
- [ ] security_opt
- [x] stop_grace_period
- [x] stop_signal
- [ ] storage_opt
- [x] sysctls
- [x] tmpfs
- [x] ulimits
  - [x] core
  - [x] data
  - [x] fsize
  - [x] memlock
  - [x] nofile
  - [x] rss
  - [x] stack
  - [x] cpu
  - [x] nproc
  - [x] as
  - [x] maxlogins
  - [x] maxsyslogins
  - [x] priority
  - [x] locks
  - [x] sigpending
  - [x] msgqueue
  - [x] nice
  - [x] rtprio
  - [x] chroot
- [x] userns_mode
- [ ] volumes
  - [ ] Short syntax
  - [ ] Long syntax
- [ ] volume_driver
- [ ] volumes_from
- [x] restart
- [ ] cpu_count
- [ ] cpu_percent
- [x] cpu_shares
- [x] cpu_period
- [x] cpu_quota
- [x] cpus
- [x] cpuset
- [ ] domainname
- [x] hostname
- [x] ipc
- [x] mac_address
- [x] mem_limit
- [x] memswap_limit
- [x] mem_swappiness
- [x] mem_reservation
- [x] oom_kill_disable
- [x] oom_score_adj
- [x] privileged
- [x] read_only
- [x] shm_size
- [x] stdin_open
- [x] tty
- [x] user
- [x] working_dir

#### [Specifying durations](https://docs.docker.com/compose/compose-file/compose-file-v2/#specifying-durations)
 - [x] us
 - [x] ms
 - [x] s
 - [x] m 
 - [x] h

#### [Specifying byte values](https://docs.docker.com/compose/compose-file/compose-file-v2/#specifying-byte-values)
 - [x] b
 - [x] k
 - [x] m
 - [x] g
 - [x] kb
 - [x] mb
 - [x] gb

#### [Volume configuration reference](https://docs.docker.com/compose/compose-file/compose-file-v2/#volume-configuration-reference)
- [ ] driver
- [ ] driver_opts
- [ ] external
- [ ] labels
- [ ] name

#### [Network configuration reference](https://docs.docker.com/compose/compose-file/compose-file-v2/#volume-configuration-reference)
- [ ] driver
- [ ] driver_opts
- [ ] enable_ipv6
- [ ] ipam
- [ ] internal
- [ ] labels
- [ ] external
- [ ] name

#### [Configs configuration reference](https://docs.docker.com/compose/compose-file/compose-file-v3/#configs-configuration-reference)

#### [Secrets configuration reference](https://docs.docker.com/compose/compose-file/compose-file-v3/#secrets-configuration-reference)

#### [Variable substitution](https://docs.docker.com/compose/compose-file/compose-file-v2/#variable-substitution)
- [x] ${VARIABLE:-default}
- [x] ${VARIABLE-default}
- [ ] ${VARIABLE:?err}
- [ ] ${VARIABLE?err}

#### [Extension fields](https://docs.docker.com/compose/compose-file/compose-file-v2/#extension-fields)
- [ ] YAML anchors
- [ ] YAML merge type