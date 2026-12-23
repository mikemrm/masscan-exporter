# Changelog

## [0.8.1](https://github.com/mikemrm/masscan-exporter/compare/v0.8.0...v0.8.1) (2026-12-23)


### Bug Fixes

* **deps:** update module github.com/adhocore/gronx to v1.20.17 ([#60](https://github.com/mikemrm/masscan-exporter/issues/60)) ([1588750](https://github.com/mikemrm/masscan-exporter/commit/15887500ccbf077ff10b7531e7d7ae69c63a2b82))
* **deps:** update module github.com/adhocore/gronx to v1.20.3 ([#52](https://github.com/mikemrm/masscan-exporter/issues/52)) ([d1e45fd](https://github.com/mikemrm/masscan-exporter/commit/d1e45fdd3767e366ccbe7a124d324b1fdc6cf0c4))
* **deps:** update module github.com/go-viper/mapstructure/v2 to v2.6.0 ([#67](https://github.com/mikemrm/masscan-exporter/issues/67)) ([a4c3067](https://github.com/mikemrm/masscan-exporter/commit/a4c3067220a0c83fd2a438ecfe908072a0c0b712))
* **deps:** update module github.com/prometheus/client_golang to v1.24.1 ([#51](https://github.com/mikemrm/masscan-exporter/issues/51)) ([dbe866f](https://github.com/mikemrm/masscan-exporter/commit/dbe866fd4d9a631603774c1201c1353feff676f3))
* **deps:** update module github.com/prometheus/client_golang to v1.25.0 ([#61](https://github.com/mikemrm/masscan-exporter/issues/61)) ([6f910f3](https://github.com/mikemrm/masscan-exporter/commit/6f910f3708c04b4f19930166cfb3535757854de5))
* **deps:** update module github.com/rs/zerolog to v1.35.1 ([#54](https://github.com/mikemrm/masscan-exporter/issues/54)) ([b065ae7](https://github.com/mikemrm/masscan-exporter/commit/b065ae7c7b900371c7b03d909a362b35e68139b0))
* **deps:** update module github.com/stretchr/testify to v1.12.1 ([#55](https://github.com/mikemrm/masscan-exporter/issues/55)) ([693cf6b](https://github.com/mikemrm/masscan-exporter/commit/693cf6bbbafb7b2b0477200e24fb0ddc514e3c12))

## [0.8.0](https://github.com/mikemrm/masscan-exporter/compare/v0.7.0...v0.8.0) (2026-01-18)


### Features

* add support for dynamically sourced config ([#34](https://github.com/mikemrm/masscan-exporter/issues/34)) ([469da1e](https://github.com/mikemrm/masscan-exporter/commit/469da1ec40b21d5facf5eb23fb7a7027b01b123c)), closes [#32](https://github.com/mikemrm/masscan-exporter/issues/32)


### Bug Fixes

* **deps:** update module github.com/go-viper/mapstructure/v2 to v2.5.0 ([#33](https://github.com/mikemrm/masscan-exporter/issues/33)) ([40acc8a](https://github.com/mikemrm/masscan-exporter/commit/40acc8a0fa54a73b5b2220dfccd2c54f5d397685))
* **release:** upload binaries ([d76723a](https://github.com/mikemrm/masscan-exporter/commit/d76723ad879b0040593550d38cb455d8daa7fdf1))

## [0.7.0](https://github.com/mikemrm/masscan-exporter/compare/v0.6.4...v0.7.0) (2025-12-14)


### Features

* **release:** build multi-arch images ([#28](https://github.com/mikemrm/masscan-exporter/issues/28)) ([97cf6a4](https://github.com/mikemrm/masscan-exporter/commit/97cf6a466755ceddac4978b9250e60c93ba0ca0d))

## [0.6.4](https://github.com/mikemrm/masscan-exporter/compare/v0.6.3...v0.6.4) (2025-12-07)


### Bug Fixes

* panic when unhealthy_failed_scrapes is configured ([44d18a9](https://github.com/mikemrm/masscan-exporter/commit/44d18a96b519e91007cc9f222509dedf3a9f896e))

## [0.6.3](https://github.com/mikemrm/masscan-exporter/compare/v0.6.2...v0.6.3) (2025-12-07)


### Bug Fixes

* **release:** correct environment variables ([8776030](https://github.com/mikemrm/masscan-exporter/commit/8776030bd7acd9809f164dd738dca12c56e59ba5))

## [0.6.2](https://github.com/mikemrm/masscan-exporter/compare/v0.6.1...v0.6.2) (2025-12-07)


### Bug Fixes

* **release:** correct chart repo ([e0df252](https://github.com/mikemrm/masscan-exporter/commit/e0df25280d6ed1f6b40d54ef565cb657572eb90e))

## [0.6.1](https://github.com/mikemrm/masscan-exporter/compare/v0.6.0...v0.6.1) (2025-12-07)


### Miscellaneous Chores

* re-release v0.6.0 ([eaae551](https://github.com/mikemrm/masscan-exporter/commit/eaae551aea36d224479fe8cd615a1fcca5652a84))

## [0.6.0](https://github.com/mikemrm/masscan-exporter/compare/v0.5.1...v0.6.0) (2025-12-07)


### Features

* add health metrics and endpoints ([#21](https://github.com/mikemrm/masscan-exporter/issues/21)) ([172fef8](https://github.com/mikemrm/masscan-exporter/commit/172fef850a4b91b064d65d4252443bfef935a0c2))
* add helm chart ([#22](https://github.com/mikemrm/masscan-exporter/issues/22)) ([081e898](https://github.com/mikemrm/masscan-exporter/commit/081e89816779b0f390a33bd75b479f777fe2e501))


### Bug Fixes

* **deps:** update module github.com/adhocore/gronx to v1.19.6 ([#9](https://github.com/mikemrm/masscan-exporter/issues/9)) ([827e265](https://github.com/mikemrm/masscan-exporter/commit/827e2653a7afab101f723272db36bf184a821570))
* **deps:** update module github.com/prometheus/client_golang to v1.23.2 ([#11](https://github.com/mikemrm/masscan-exporter/issues/11)) ([db3e9b0](https://github.com/mikemrm/masscan-exporter/commit/db3e9b06c47d78884a506fdef7cdc72b6318f911))
* **deps:** update module github.com/spf13/cobra to v1.10.2 ([#14](https://github.com/mikemrm/masscan-exporter/issues/14)) ([caab0e5](https://github.com/mikemrm/masscan-exporter/commit/caab0e50c5c2ecdb18c32b7ec9746849d8172af6))
* **deps:** update module github.com/spf13/viper to v1.21.0 ([#16](https://github.com/mikemrm/masscan-exporter/issues/16)) ([f25f815](https://github.com/mikemrm/masscan-exporter/commit/f25f81569e6e253276eff3f14516454da09e5fdb))
* gracefully handle no ports found ([#20](https://github.com/mikemrm/masscan-exporter/issues/20)) ([fcfd365](https://github.com/mikemrm/masscan-exporter/commit/fcfd365570cf9533456c9e8373608b685d3cfcb8))

## [0.5.1](https://github.com/mikemrm/masscan-exporter/compare/v0.5.0...v0.5.1) (2025-04-26)


### Bug Fixes

* add docs referencing the grafana dashboard id to import ([bfa97b2](https://github.com/mikemrm/masscan-exporter/commit/bfa97b2722c2db8f768c6e22794d3faf98f2c099))
* add license ([62046a3](https://github.com/mikemrm/masscan-exporter/commit/62046a3575b335ecf7ac3a6f678e586b36b6081b))
* cleanup some unused code, add grafana dashboard ([2eb1533](https://github.com/mikemrm/masscan-exporter/commit/2eb15333fdb5f9b8264caf6e5e982e5dc1d220b1))

## [0.5.0](https://github.com/mikemrm/masscan-exporter/compare/v0.4.0...v0.5.0) (2025-04-26)


### Features

* changes to supporting multiple collectors ([935f935](https://github.com/mikemrm/masscan-exporter/commit/935f935c867a1b7935423410d3569c16cbf8e5ae))

## [0.4.0](https://github.com/mikemrm/masscan-exporter/compare/v0.3.0...v0.4.0) (2025-04-25)


### Features

* add caching ([71bbfc2](https://github.com/mikemrm/masscan-exporter/commit/71bbfc2b91a12ddd486dd5fcaaa2707ce71ed9b2))
* support providing a masscan config or config path ([99b3c96](https://github.com/mikemrm/masscan-exporter/commit/99b3c96afd092d678278d307853d868d82b9727c))


### Bug Fixes

* remove old main ([859f969](https://github.com/mikemrm/masscan-exporter/commit/859f9698bad003b3b3c5e42d015a2f38d2075a54))

## [0.3.0](https://github.com/mikemrm/masscan-exporter/compare/v0.2.0...v0.3.0) (2025-04-20)


### Features

* include scrape seconds as a metric ([aa73177](https://github.com/mikemrm/masscan-exporter/commit/aa73177a218911899137667f2ed00e8dc835d10d))

## [0.2.0](https://github.com/mikemrm/masscan-exporter/compare/v0.1.1...v0.2.0) (2025-04-20)


### Features

* ensure only a single scrape happens at a time ([1de8749](https://github.com/mikemrm/masscan-exporter/commit/1de8749216d2a14c243468d58c27c100f412efc6))

## [0.1.1](https://github.com/mikemrm/masscan-exporter/compare/v0.1.0...v0.1.1) (2025-04-19)


### Bug Fixes

* add missing libpcap ([9b935a4](https://github.com/mikemrm/masscan-exporter/commit/9b935a4b5309507ed8e6eb758344567ac8cced5f))

## 0.1.0 (2025-04-19)


### Features

* initial commit ([1c66fee](https://github.com/mikemrm/masscan-exporter/commit/1c66fee7e9ad4c75cc3da4efe5972bf5a4145702))


### Bug Fixes

* update example to show more results ([4f8009c](https://github.com/mikemrm/masscan-exporter/commit/4f8009c66db823514c04106d773f6ed32097a582))


### Miscellaneous Chores

* release 0.1.0 ([265fa97](https://github.com/mikemrm/masscan-exporter/commit/265fa971a6a22f2c875e474172d2dfcca0f94c61))
