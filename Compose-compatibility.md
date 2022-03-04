#### [Service configuration reference](https://docs.docker.com/compose/compose-file/compose-file-v2/#service-configuration-reference)
- [ ] blkio_config
  - [ ] device_read_bps, device_write_bps
  - [ ] device_read_iops, device_write_iops
  - [ ] weight
  - [ ] weight_device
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
- [ ] cap_add, cap_drop
- [ ] cgroup_parent
- [ ] command
- [ ] container_name
- [ ] cpu_rt_runtime, cpu_rt_period
- [ ] device_cgroup_rules
- [ ] devices
- [ ] depends_on
- [x] dns
- [ ] dns_opt
- [ ] dns_search
- [ ] entrypoint
- [x] env_file
- [x] environment
- [x] expose
- [ ] extends
- [ ] external_links
- [x] extra_hosts
- [ ] group_add
- [ ] healthcheck
- [x] image
- [x] init
- [ ] isolation
- [ ] labels
- [ ] links
- [ ] logging
- [ ] network_mode
- [ ] networks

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

#### [Variable substitution](https://docs.docker.com/compose/compose-file/compose-file-v2/#variable-substitution)
- [x] ${VARIABLE:-default}
- [x] ${VARIABLE-default}
- [ ] ${VARIABLE:?err}
- [ ] ${VARIABLE?err}

#### [Extension fields](https://docs.docker.com/compose/compose-file/compose-file-v2/#extension-fields)
- [ ] YAML anchors
- [ ] YAML merge type