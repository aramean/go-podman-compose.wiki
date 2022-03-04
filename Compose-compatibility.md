#### [Volume configuration reference](https://docs.docker.com/compose/compose-file/compose-file-v2/#volume-configuration-reference):
- [ ] driver
- [ ] driver_opts
- [ ] external
- [ ] labels
- [ ] name

#### [Network configuration reference](https://docs.docker.com/compose/compose-file/compose-file-v2/#volume-configuration-reference):
- [ ] driver
- [ ] driver_opts
- [ ] enable_ipv6
- [ ] ipam
- [ ] internal
- [ ] labels
- [ ] external
- [ ] name

#### [Variable substitution](https://docs.docker.com/compose/compose-file/compose-file-v2/#variable-substitution):
- [x] ${VARIABLE:-default}
- [x] ${VARIABLE-default}
- [ ] ${VARIABLE:?err}
- [ ] ${VARIABLE?err}

#### [Extension fields](https://docs.docker.com/compose/compose-file/compose-file-v2/#extension-fields):
- [ ] YAML anchors
- [ ] YAML merge type