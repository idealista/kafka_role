# Change Log

All notable changes to this project will be documented in this file.
This project adheres to [Semantic Versioning](http://semver.org/) and [Keep a changelog](https://github.com/olivierlacan/keep-a-changelog).

## [Unreleased](https://github.com/idealista/kafka_role/tree/develop)

## Fixed

- Use `--bootstrap-server` instead of the removed `--zookeeper` option when altering or deleting topics on Kafka 3.0+
- Start controller-only and broker-only KRaft nodes with `controller.properties` / `broker.properties`
- Do not wait for the client listener on controller-only KRaft nodes
- Normalize compound ACL operation names (`DESCRIBE_CONFIGS` -> `DescribeConfigs`) when removing ACLs

## [3.2.0](https://github.com/idealista/kafka_role/tree/3.2.0) (2026-04-06)

## Added

- Add `kafka_plugins_tasks` support to allow running custom plugin installation tasks
- Add `kafka_extra_tasks` support to allow running arbitrary extra tasks after role execution

## Changed

- Bump default Kafka version to 4.2.0
- Remove `controller.quorum.voters` from default KRaft configuration (replaced by `controller.quorum.bootstrap.servers`)
- Update molecule default scenario to Kafka 4.2.0 and remove `kafka_controller_quorum_voters` from group_vars
- Add `DOCKER_CLIENTS` listener to molecule default scenario for external client access
- Fix comment typo in `defaults/main/kafka-cfg.yml` (`roker_cfg_default` → `broker_cfg_default`)
- Update README wording for `controller.quorum.voters` example

## Breaking Changes

- `controller.quorum.voters` is no longer set by default. Users relying on it must add it explicitly via `broker_cfg_extra`

## [3.1.0](https://github.com/idealista/kafka_role/tree/3.1.0) (2026-01-30)

## Changed

- Bump Kafka version to 4.1.0
- Add kafka_limit_nofile parameter with recommended values for file descriptor limits
- Refactor topic management tasks to improve clarity and structure
- Tag tasks related to Kafka topics configuration for better organization
- Update service template to include LimitNOFILE setting

## [3.0.0](https://github.com/idealista/kafka_role/tree/2.0.0) (2025-09-03)

## Added

- Updated role to support Kafka 4.X versions

## Changed

- Updated default Kafka version to 4.0.0
- Refactored configuration templates for better maintainability
- Updated molecule test scenarios
- Improved error handling and validation
- Updated molecule test scenarios
- Updated Readme with examples and explanations

## Fixed

- Resolved compatibility issues with newer Python versions

## [2.0.0](https://github.com/idealista/kafka_role/tree/2.0.0) (2024-02-05)

## Added

- ACLs handling

## Changed

- Updated role to allow install of 3.X versions
- Updated test-requirements
- Updated linting
- Updated molecule default scenario
- Updated molecule tests
- Updated travis config file
- [.gitattributes linguist detection](https://github.com/idealista/kafka_role/pull/104) by @YaraGomezSaiz
- [Service listening timeout parametrizable](https://github.com/idealista/kafka_role/pull/98) by @devnix

## Fixed

- Update tasks modules to use FQDN

## Deprecated

- Buster general support


## [1.15.0](https://github.com/idealista/kafka_role/tree/1.15.0) (2021-12-17)

## Added

- *[#95](https://github.com/idealista/kafka_role/issues/95) Support for agent installation.* @jmonterrubio

## [1.14.0](https://github.com/idealista/kafka_role/tree/1.14.0) (2020-12-03)

## Changed

- *[#81](https://github.com/idealista/kafka_role/issues/81) Allowing to override kafka_mirror uri via group_vars* @dortegau

## [1.13.2](https://github.com/idealista/kafka_role/tree/1.13.2) (2019-08-06)

## Fixed

- *[#78](https://github.com/idealista/kafka-role/issues/78) Fixed not removable topics was only considering the first one in the list* @jmonterrubio

## [1.13.1](https://github.com/idealista/kafka_role/tree/1.13.1) (2019-04-01)

## Fixed

- *[#75](https://github.com/idealista/kafka-role/issues/75) Default kafka version 2.2.0* @frantsao

## Changed

- *[#73](https://github.com/idealista/kafka_role/issues/73) Rename role* @frantsao

## [1.13.0](https://github.com/idealista/kafka_role/tree/1.13.0) (2019-03-20)

## Added

- *[#70](https://github.com/idealista/kafka_role/issues/70) Provide list of not removable topics* @jmonterrubio

## [1.12.1](https://github.com/idealista/kafka_role/tree/1.12.1) (2019-02-19)

## Fixed

- *[#65](https://github.com/idealista/kafka_role/issues/65) Remove space before extra properties* @jmonterrubio

## [1.12.0](https://github.com/idealista/kafka_role/tree/1.12.0) (2019-02-12)

## [Full Changelog](https://github.com/idealista/kafka_role/compare/1.11.0...1.12.0)

## Added

- *[#62](https://github.com/idealista/kafka_role/issues/62) Provide the KAFKA_JVM_PERFORMANCE_OPTS* @jmonterrubio

## [1.11.0](https://github.com/idealista/kafka_role/tree/1.11.0) (2019-02-05)

## Fixed

- *[#59](https://github.com/idealista/kafka_role/issues/59) Fix scala version cannot be setted* @jmonterrubio

## Changed

- *[#59](https://github.com/idealista/kafka_role/issues/59) Set 2.12 as default scala version* @jmonterrubio

## [1.10.0](https://github.com/idealista/kafka_role/tree/1.10.0) (2019-01-30)

## Added

- *[#56](https://github.com/idealista/kafka_role/issues/56) Configure topic properties* @jmonterrubio

## Changed

- *[#56](https://github.com/idealista/kafka_role/issues/56) Remove compatibility with ansible < 2.7* @jmonterrubio

## [1.9.0](https://github.com/idealista/kafka_role/tree/1.9.0) (2018-12-18)

## Changed

- *Default kafka version 2.1.0* @jmonterrubio

## Fixed

- *[#53](https://github.com/idealista/kafka_role/issues/53) Fix problem removing topics in python 3* @jmonterrubio

## [1.8.1](https://github.com/idealista/kafka_role/tree/1.8.1) (2018-11-13)

## Fixed

- *[#51](https://github.com/idealista/kafka_role/issues/51) Fix alter kafka topics* @jmonterrubio

## [1.8.0](https://github.com/idealista/kafka_role/tree/1.8.0) (2018-10-31)

## Added

- *Add Kafka_OPTS hook* @john-delivuk

## Fixed

- *[#48](https://github.com/idealista/kafka_role/issues/48) Fix error creating topics in a second launch* @jmonterrubio

## [1.7.1](https://github.com/idealista/kafka_role/tree/1.7.1) (2018-10-29)

## Fixed

- *[#45](https://github.com/idealista/kafka_role/issues/45) Avoided remove all internal topics* @jmonterrubio

## [1.7.0](https://github.com/idealista/kafka_role/tree/1.7.0) (2018-10-29)

## Fixed

- *[#40](https://github.com/idealista/kafka_role/issues/40) Avoided remove __consumer_offsets internal topic* @jmonterrubio

## Added

- *[#39](https://github.com/idealista/kafka_role/issues/39) Add extra configuration properties* @jmonterrubio

## [1.6.0](https://github.com/idealista/kafka_role/tree/1.6.0) (2018-10-09)

## Added

- *[#33](https://github.com/idealista/kafka_role/issues/33) Enable or disable GC log by configuration* @jmonterrubio
- *[#35](https://github.com/idealista/kafka_role/issues/35) Remove old kafka installation* @jmonterrubio
- *[#36](https://github.com/idealista/kafka_role/issues/36) Configure topics from role* @jmonterrubio

## Changed

- *[#34](https://github.com/idealista/kafka_role/issues/34) Use goss instead of testinfra for molecule test* @jmonterrubio

## [1.5.0](https://github.com/idealista/kafka_role/tree/1.5.0) (2018-06-06)

## [Full Changelog](https://github.com/idealista/kafka_role/compare/1.4.0...1.5.0)

## Added

- *[#28](https://github.com/idealista/kafka_role/issues/28) Adding new variables to server.properties template* @amanzanotejon
- *[#30](https://github.com/idealista/kafka_role/issues/30) Kafka.service, log4j.properties and server.properties can be provided via playbooks* @jnogol

## [1.4.0](https://github.com/idealista/kafka_role/tree/1.4.0) (2018-06-06)

## [Full Changelog](https://github.com/idealista/kafka_role/compare/1.3.1...1.4.0)

## Changed

- *[#20](https://github.com/idealista/kafka_role/issues/20) Update to kafka v1.1* @eskabetxe

## Fixed

- *[#26](https://github.com/idealista/kafka_role/issues/26) Testinfra tests don't pass under Vagrant* @eskabetxe

## [1.3.1](https://github.com/idealista/kafka_role/tree/1.3.1) (2018-02-27)

## [Full Changelog](https://github.com/idealista/kafka_role/compare/1.3.0...1.3.1)

## Changed

- *[#23](https://github.com/idealista/kafka_role/issues/23) Using Vagrant hostmanager instead of Landrush* @dortegau

## Fixed

- *[#22](https://github.com/idealista/kafka_role/pull/22) Picking up Xms correctly from KAFKA_HEAP_OPTS environment variable* @didumgai

## [1.3.0](https://github.com/idealista/kafka_role/tree/1.3.0) (2018-02-01)

## [Full Changelog](https://github.com/idealista/kafka_role/compare/1.2.0...1.3.0)

## Added

- *[#13](https://github.com/idealista/kafka_role/issues/13) Enable delete topics property* @jmonterrubio
- *[#12](https://github.com/idealista/kafka_role/issues/12) Enable auto create topics property* @jmonterrubio

## Changed

- *Use uvigo's mirror to download Kafka* @jnogol
- *[#16](https://github.com/idealista/kafka_role/pull/16) Remove Java role dependency* @maqdev

## Fixed

- *Fix Kafka errored version* @jnogol
- *[#16](https://github.com/idealista/kafka_role/pull/16) Create data path if not exists* @maqdev

## [1.2.0](https://github.com/idealista/kafka_role/tree/1.2.0) (2017-05-19)

## [Full Changelog](https://github.com/idealista/kafka_role/compare/1.1.0...1.2.0)

## Changed

- *[#5](https://github.com/idealista/kafka_role/issues/5) Added kafka_hosts var to fix broker id issue* @jmonterrubio

## [1.1.0](https://github.com/idealista/kafka_role/tree/1.1.0) (2017-04-04)

## [Full Changelog](https://github.com/idealista/kafka_role/compare/1.0.0...1.1.0)

## Changed

- *[#2](https://github.com/idealista/kafka_role/issues/2) Change defaults vars and improve installation* @jmonterrubio

## [1.0.0](https://github.com/idealista/kafka_role/tree/1.0.0) (2017-02-28)

### Added

- *First release*
