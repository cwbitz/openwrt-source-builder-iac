# Changelog

## [0.7.8](https://github.com/cwbitz/openwrt-source-builder-iac/compare/v0.7.7...v0.7.8) (2026-12-26)


### Bug Fixes

* **bootstrap:** add admin as the last SSH bootstrap identity ([#19](https://github.com/cwbitz/openwrt-source-builder-iac/issues/19)) ([35df27b](https://github.com/cwbitz/openwrt-source-builder-iac/commit/35df27b0c3174fbce34c90c2567754168911a4f4))

## [0.7.7](https://github.com/cwbitz/openwrt-source-builder-iac/compare/v0.7.6...v0.7.7) (2026-12-25)


### Features

* **vault:** enforce rotate policy, add make set, and converge PAM passwords ([#15](https://github.com/cwbitz/openwrt-source-builder-iac/issues/15)) ([8e4e4d0](https://github.com/cwbitz/openwrt-source-builder-iac/commit/8e4e4d02e87e22e3aa81f55efddb6ab732b907fa))

## [0.7.6](https://github.com/cwbitz/openwrt-source-builder-iac/compare/v0.7.5...v0.7.6) (2026-12-23)


### Bug Fixes

* **bootstrap:** read admin username in public key specs ([#13](https://github.com/cwbitz/openwrt-source-builder-iac/issues/13)) ([a60e6a3](https://github.com/cwbitz/openwrt-source-builder-iac/commit/a60e6a324d829006bbaac9d7a9ba41a390bff225))

## [0.7.5](https://github.com/cwbitz/openwrt-source-builder-iac/compare/v0.7.4...v0.7.5) (2026-12-23)


### ⚠ BREAKING CHANGES

* **users:** 

### Features

* **users:** feat(users)!:  ([cb5f85d](https://github.com/cwbitz/openwrt-source-builder-iac/commit/cb5f85d966694f07d79d196e823eaf2da3d2146f))

## [0.7.4](https://github.com/cwbitz/openwrt-source-builder-iac/compare/v0.7.3...v0.7.4) (2026-12-21)


### Bug Fixes

* **build:** give the build container a stable hostname ([#8](https://github.com/cwbitz/openwrt-source-builder-iac/issues/8)) ([d56301c](https://github.com/cwbitz/openwrt-source-builder-iac/commit/d56301cc7b0e73786fbc1406cb59dca69d1be68e))

## [0.7.3](https://github.com/cwbitz/openwrt-source-builder-iac/compare/v0.7.2...v0.7.3) (2026-12-21)


### Bug Fixes

* **info:** list profiles from subtarget image definitions ([#5](https://github.com/cwbitz/openwrt-source-builder-iac/issues/5)) ([c36d6f5](https://github.com/cwbitz/openwrt-source-builder-iac/commit/c36d6f508ce5e0fb60e1f1132affbc503bf64031))

## [0.7.2](https://github.com/cwbitz/openwrt-source-builder-iac/compare/v0.7.1...v0.7.2) (2026-12-21)


### Bug Fixes

* **build:** keep the source tree's dl mountpoint owned by the build user ([#3](https://github.com/cwbitz/openwrt-source-builder-iac/issues/3)) ([7b6bb2f](https://github.com/cwbitz/openwrt-source-builder-iac/commit/7b6bb2f6d8c620c4c0f98f6170b906b694454481))

## [0.7.1](https://github.com/cwbitz/openwrt-source-builder-iac/compare/v0.7.0...v0.7.1) (2026-12-21)


### Miscellaneous Chores

* release 0.7.1 ([81d127d](https://github.com/cwbitz/openwrt-source-builder-iac/commit/81d127d3547e9a78517ada216d6200cebd51df84))

## [0.7.0](https://github.com/cwbitz/openwrt-source-builder-iac/compare/v0.6.2...v0.7.0) (2026-12-21)


### ⚠ BREAKING CHANGES

* **build:** use FORCE as the single host-rebuild override ([#84](https://github.com/cwbitz/openwrt-source-builder-iac/issues/84))

### Bug Fixes

* **bootstrap:** reference users.admin.create in refusal messages ([#87](https://github.com/cwbitz/openwrt-source-builder-iac/issues/87)) ([6c2c98b](https://github.com/cwbitz/openwrt-source-builder-iac/commit/6c2c98bd585719a9c8313641f1c20e5bc3acc357))
* **sshd:** verify effective hardening reliably on shared hosts ([#85](https://github.com/cwbitz/openwrt-source-builder-iac/issues/85)) ([b80e8e5](https://github.com/cwbitz/openwrt-source-builder-iac/commit/b80e8e53d6ce7cd76e2151addd5a0359248ab551))


### Code Refactoring

* **build:** use FORCE as the single host-rebuild override ([#84](https://github.com/cwbitz/openwrt-source-builder-iac/issues/84)) ([553dd70](https://github.com/cwbitz/openwrt-source-builder-iac/commit/553dd7038f689b6ded65dc54763dfb3dbef80383))

## [0.6.2](https://github.com/cwbitz/openwrt-source-builder-iac/compare/v0.6.1...v0.6.2) (2026-12-21)


### Bug Fixes

* **build:** handle changed host keys reliably during refresh and probe ([#83](https://github.com/cwbitz/openwrt-source-builder-iac/issues/83)) ([83a5c87](https://github.com/cwbitz/openwrt-source-builder-iac/commit/83a5c87199ade285e0b6fcb1da1d8819fee60e14))

## [0.6.1](https://github.com/cwbitz/openwrt-source-builder-iac/compare/v0.6.0...v0.6.1) (2026-12-21)


### Features

* **vault:** add make rotate for generated secrets ([#81](https://github.com/cwbitz/openwrt-source-builder-iac/issues/81)) ([51c74b1](https://github.com/cwbitz/openwrt-source-builder-iac/commit/51c74b14fe197f48d04eff4dc49e92ad68d779a3))

## [0.6.0](https://github.com/cwbitz/openwrt-source-builder-iac/compare/v0.5.6...v0.6.0) (2026-12-16)


### ⚠ BREAKING CHANGES

* **users:** adopt the shared users and sshd contract

### Bug Fixes

* **vault:** encrypt the vault scaffolded by make prep ([02dcf48](https://github.com/cwbitz/openwrt-source-builder-iac/commit/02dcf48a51bf82e775f0c37816d364a9b3f11042))


### Code Refactoring

* **users:** adopt the shared users and sshd contract ([888f265](https://github.com/cwbitz/openwrt-source-builder-iac/commit/888f265eb78f5902b908421a35904243b899b954))

## [0.5.6](https://github.com/cwbitz/openwrt-source-builder-iac/compare/v0.5.5...v0.5.6) (2026-12-16)


### Bug Fixes

* **ci:** treat pre-1.0 minor bumps as potentially breaking ([305d942](https://github.com/cwbitz/openwrt-source-builder-iac/commit/305d942017ea82995ad6f7f6f04ed61f3ff149dc))

## [0.5.5](https://github.com/cwbitz/openwrt-source-builder-iac/compare/v0.5.4...v0.5.5) (2026-12-09)


### Bug Fixes

* **scripts:** resolve the ansible interpreter from either ansible binary ([#72](https://github.com/cwbitz/openwrt-source-builder-iac/issues/72)) ([ca1cbe6](https://github.com/cwbitz/openwrt-source-builder-iac/commit/ca1cbe612e29e3b37d7f7638593de559ed448106))

## [0.5.4](https://github.com/cwbitz/openwrt-source-builder-iac/compare/v0.5.3...v0.5.4) (2026-12-09)


### Bug Fixes

* **vault:** read vaults through the Ansible vault API ([#69](https://github.com/cwbitz/openwrt-source-builder-iac/issues/69)) ([722e4ee](https://github.com/cwbitz/openwrt-source-builder-iac/commit/722e4ee323d2db3ceda4d386ee1c151413452432))

## [0.5.3](https://github.com/cwbitz/openwrt-source-builder-iac/compare/v0.5.2...v0.5.3) (2026-12-08)


### Features

* **make:** refresh the SSH host keys before building ([1a645b9](https://github.com/cwbitz/openwrt-source-builder-iac/commit/1a645b9dce1d528303f30c6ac1c57f3bab56c2ab))


### Bug Fixes

* **buildroot:** request nftables-json instead of the virtual nftables ([715ca5a](https://github.com/cwbitz/openwrt-source-builder-iac/commit/715ca5a9458b4866409e42720d03f953fc638125))

## [0.5.2](https://github.com/cwbitz/openwrt-source-builder-iac/compare/v0.5.1...v0.5.2) (2026-12-07)


### Features

* **buildroot:** merge shared router prerequisites into router variants ([#63](https://github.com/cwbitz/openwrt-source-builder-iac/issues/63)) ([59f4b89](https://github.com/cwbitz/openwrt-source-builder-iac/commit/59f4b89636905bcb67969804a73ef4fdf2b31d25))

## [0.5.1](https://github.com/cwbitz/openwrt-source-builder-iac/compare/v0.5.0...v0.5.1) (2026-11-27)


### Bug Fixes

* **buildroot:** run defconfig before the optional make clean ([#59](https://github.com/cwbitz/openwrt-source-builder-iac/issues/59)) ([59f6a25](https://github.com/cwbitz/openwrt-source-builder-iac/commit/59f6a254ada3e455e0d90d6555e165e591aedd28))

## [0.5.0](https://github.com/cwbitz/openwrt-source-builder-iac/compare/v0.4.0...v0.5.0) (2026-11-21)


### ⚠ BREAKING CHANGES

* **inventory:** the Docker mirror list moved from `docker_registry_mirrors` to `mirrors.docker_registry`; a value under the old name is ignored.

### Features

* **inventory:** add a package-mirror knob for the build environment ([a97b310](https://github.com/cwbitz/openwrt-source-builder-iac/commit/a97b310e5f5674e6dc709df206f62dcbc4dc392d))
* **inventory:** keep test machines out of the default run ([1c87e18](https://github.com/cwbitz/openwrt-source-builder-iac/commit/1c87e1849bfe7dd4693c55facbc9835039d7ff1e))


### Bug Fixes

* **make:** pass the host limit as one unquoted word ([2b194b2](https://github.com/cwbitz/openwrt-source-builder-iac/commit/2b194b23fda04b011fc9a42dfa9ca41e085471a0))

## [0.4.0](https://github.com/cwbitz/openwrt-source-builder-iac/compare/v0.3.5...v0.4.0) (2026-11-21)


### ⚠ BREAKING CHANGES

* **inventory:** `group_vars/builders/main.yml` must move the key paths under `ssh_keys.<id>.{pubkey,privkey}`, and `host_admin_username` / `create_admin_account` are now `admin_username` / `create_admin_user`. Values under the old names are ignored.

### Code Refactoring

* **inventory:** nest the SSH key paths per identity ([2d9f1d5](https://github.com/cwbitz/openwrt-source-builder-iac/commit/2d9f1d59411a47a242df5e06908ae47d15a2a080))

## [0.3.5](https://github.com/cwbitz/openwrt-source-builder-iac/compare/v0.3.4...v0.3.5) (2026-11-21)


### Bug Fixes

* **bootstrap:** wait for a busy APT lock ([7b7ef84](https://github.com/cwbitz/openwrt-source-builder-iac/commit/7b7ef84744b5c67301dfd34f18f97d4c7221a81f))

## [0.3.4](https://github.com/cwbitz/openwrt-source-builder-iac/compare/v0.3.3...v0.3.4) (2026-11-21)


### Features

* **make:** add a print target ([#45](https://github.com/cwbitz/openwrt-source-builder-iac/issues/45)) ([d8e6445](https://github.com/cwbitz/openwrt-source-builder-iac/commit/d8e6445ae10527bb7e79750da2181e23d08f7460))

## [0.3.3](https://github.com/cwbitz/openwrt-source-builder-iac/compare/v0.3.2...v0.3.3) (2026-11-21)


### Features

* **make:** add a dry-run target ([#43](https://github.com/cwbitz/openwrt-source-builder-iac/issues/43)) ([06e1900](https://github.com/cwbitz/openwrt-source-builder-iac/commit/06e190072b6b5e120ab534b1e0be812d4c9c929a))

## [0.3.2](https://github.com/cwbitz/openwrt-source-builder-iac/compare/v0.3.1...v0.3.2) (2026-11-21)


### Features

* **make:** imply HOST when the inventory holds one machine ([#41](https://github.com/cwbitz/openwrt-source-builder-iac/issues/41)) ([40fb234](https://github.com/cwbitz/openwrt-source-builder-iac/commit/40fb2348dee5ab1641943f747ac17d03c94246f3))

## [0.3.1](https://github.com/cwbitz/openwrt-source-builder-iac/compare/v0.3.0...v0.3.1) (2026-11-19)


### Features

* **make:** select hosts with a comma-separated HOST ([#37](https://github.com/cwbitz/openwrt-source-builder-iac/issues/37)) ([8be49b8](https://github.com/cwbitz/openwrt-source-builder-iac/commit/8be49b8b54654f58216b319a19b19df0669e358b))

## [0.3.0](https://github.com/cwbitz/openwrt-source-builder-iac/compare/v0.2.7...v0.3.0) (2026-11-19)


### ⚠ BREAKING CHANGES

* **make:** name the targets after the operation ([#35](https://github.com/cwbitz/openwrt-source-builder-iac/issues/35))

### Code Refactoring

* **make:** name the targets after the operation ([#35](https://github.com/cwbitz/openwrt-source-builder-iac/issues/35)) ([6c7b8c6](https://github.com/cwbitz/openwrt-source-builder-iac/commit/6c7b8c66ced7627d28824a41a9a4b1b629155c08))

## [0.2.7](https://github.com/cwbitz/openwrt-source-builder-iac/compare/v0.2.6...v0.2.7) (2026-11-18)


### Features

* **make:** select machines and task slices with HOST and TAGS ([#31](https://github.com/cwbitz/openwrt-source-builder-iac/issues/31)) ([42b64d3](https://github.com/cwbitz/openwrt-source-builder-iac/commit/42b64d369b842d0f0cbaae5e3789ab6945fc0b28))

## [0.2.6](https://github.com/cwbitz/openwrt-source-builder-iac/compare/v0.2.5...v0.2.6) (2026-11-16)


### Features

* **make:** add a rebuilt-host reset switch ([#29](https://github.com/cwbitz/openwrt-source-builder-iac/issues/29)) ([99279d8](https://github.com/cwbitz/openwrt-source-builder-iac/commit/99279d83ed827b33e971602d83176f0a134344f7))

## [0.2.5](https://github.com/cwbitz/openwrt-source-builder-iac/compare/v0.2.4...v0.2.5) (2026-11-16)


### Bug Fixes

* **build:** disable the binary repository of source-only feeds ([#26](https://github.com/cwbitz/openwrt-source-builder-iac/issues/26)) ([89096bb](https://github.com/cwbitz/openwrt-source-builder-iac/commit/89096bb683190111de494dc2ef7107d32b6be643))

## [0.2.4](https://github.com/cwbitz/openwrt-source-builder-iac/compare/v0.2.3...v0.2.4) (2026-11-12)


### Bug Fixes

* **vault:** refuse a vault edit that would drop newly written secrets ([#24](https://github.com/cwbitz/openwrt-source-builder-iac/issues/24)) ([2dc757c](https://github.com/cwbitz/openwrt-source-builder-iac/commit/2dc757cc9648dde44a97fd1e4bff6e8f600f2e3a))

## [0.2.3](https://github.com/cwbitz/openwrt-source-builder-iac/compare/v0.2.2...v0.2.3) (2026-11-09)


### Bug Fixes

* **build:** include curl in the build image ([#22](https://github.com/cwbitz/openwrt-source-builder-iac/issues/22)) ([f83e16b](https://github.com/cwbitz/openwrt-source-builder-iac/commit/f83e16b76461aa56ebf0a0336077aebd37d4d496))

## [0.2.2](https://github.com/cwbitz/openwrt-source-builder-iac/compare/v0.2.1...v0.2.2) (2026-11-09)


### Bug Fixes

* **build:** verify requested packages in the image manifest ([#20](https://github.com/cwbitz/openwrt-source-builder-iac/issues/20)) ([ccd2204](https://github.com/cwbitz/openwrt-source-builder-iac/commit/ccd220496339fe973335b67edb002c6b11595dfe))

## [0.2.1](https://github.com/cwbitz/openwrt-source-builder-iac/compare/v0.2.0...v0.2.1) (2026-11-09)


### Features

* **source:** support extra package feeds ([#18](https://github.com/cwbitz/openwrt-source-builder-iac/issues/18)) ([43fb0f5](https://github.com/cwbitz/openwrt-source-builder-iac/commit/43fb0f57f4fdc041687cea016950ae804c9f699d))

## [0.2.0](https://github.com/cwbitz/openwrt-source-builder-iac/compare/v0.1.6...v0.2.0) (2026-11-06)


### ⚠ BREAKING CHANGES

* **make:** rename EXTRA to ANSIBLE_ARGS ([#16](https://github.com/cwbitz/openwrt-source-builder-iac/issues/16))

### Code Refactoring

* **make:** rename EXTRA to ANSIBLE_ARGS ([#16](https://github.com/cwbitz/openwrt-source-builder-iac/issues/16)) ([4df0bc4](https://github.com/cwbitz/openwrt-source-builder-iac/commit/4df0bc45e00b5bdc37a123bbf17e38a24b4acf6b))

## [0.1.6](https://github.com/cwbitz/openwrt-source-builder-iac/compare/v0.1.5...v0.1.6) (2026-11-05)


### Features

* **source:** allow non-package kconfig switches per variant ([#14](https://github.com/cwbitz/openwrt-source-builder-iac/issues/14)) ([98835fe](https://github.com/cwbitz/openwrt-source-builder-iac/commit/98835fe8cb710f3fefbce582b6ed448f63022921))

## [0.1.5](https://github.com/cwbitz/openwrt-source-builder-iac/compare/v0.1.4...v0.1.5) (2026-11-05)


### Bug Fixes

* **build:** fail when the feeds or a requested package go missing ([#12](https://github.com/cwbitz/openwrt-source-builder-iac/issues/12)) ([067416e](https://github.com/cwbitz/openwrt-source-builder-iac/commit/067416eb42d5b77709ec8866357b0c25b51b241d))

## [0.1.4](https://github.com/cwbitz/openwrt-source-builder-iac/compare/v0.1.3...v0.1.4) (2026-11-05)


### Bug Fixes

* **artifacts:** use the sourcebuilder backend marker in the artifact id ([#10](https://github.com/cwbitz/openwrt-source-builder-iac/issues/10)) ([05756d5](https://github.com/cwbitz/openwrt-source-builder-iac/commit/05756d5d1e23fa77f0e33ee05045f578812d3b01))

## [0.1.3](https://github.com/cwbitz/openwrt-source-builder-iac/compare/v0.1.2...v0.1.3) (2026-11-05)


### Bug Fixes

* **artifacts:** drop the previous fetch before copying a new one ([#7](https://github.com/cwbitz/openwrt-source-builder-iac/issues/7)) ([bb59bca](https://github.com/cwbitz/openwrt-source-builder-iac/commit/bb59bca9ee8b975cced471cf33d933618d3362f8))

## [0.1.2](https://github.com/cwbitz/openwrt-source-builder-iac/compare/v0.1.1...v0.1.2) (2026-11-05)


### Bug Fixes

* **build:** enable IMAGEOPT so the version options are not dropped ([#5](https://github.com/cwbitz/openwrt-source-builder-iac/issues/5)) ([a96e86b](https://github.com/cwbitz/openwrt-source-builder-iac/commit/a96e86bde1a3a7227629e6fe0960d08e51baf27e))

## [0.1.1](https://github.com/cwbitz/openwrt-source-builder-iac/compare/v0.1.0...v0.1.1) (2026-11-05)


### Features

* **build:** put the source version back in the firmware file names ([#3](https://github.com/cwbitz/openwrt-source-builder-iac/issues/3)) ([475114a](https://github.com/cwbitz/openwrt-source-builder-iac/commit/475114ad07dd74216bcca6b39cd3501b8aec7477))

## 0.1.0 (2026-11-05)


### ⚠ BREAKING CHANGES

* **schema:** `target_profile` and `source.build_image` are no longer variant keys; move the profile under `source` and drop `build_image`.

### Features

* **artifacts:** name the artifact directory after a variant digest ([dccca39](https://github.com/cwbitz/openwrt-source-builder-iac/commit/dccca39ee35d98f5ea4465615a8d0343dde22b0d))
* **build-image:** namespace the image and consume an override as-is ([984ba09](https://github.com/cwbitz/openwrt-source-builder-iac/commit/984ba09caba46e242bc9044eb53d776051cf057d))
* **build-image:** resolve the build image per variant and build local layers ([1d36fcb](https://github.com/cwbitz/openwrt-source-builder-iac/commit/1d36fcbb8add5fe97071a92a5a6765f96de0df59))
* **build-image:** ship a tracked example for machine-local layers ([f802776](https://github.com/cwbitz/openwrt-source-builder-iac/commit/f8027768a826b2a2b4e66082114c9c3303f607f8))
* **buildroot:** add the source build role ([f142e5e](https://github.com/cwbitz/openwrt-source-builder-iac/commit/f142e5e056c64c89817b142ee9e9614c2cf9c39e))
* **helpers:** add the shared vault and secret helpers ([9f9bdfe](https://github.com/cwbitz/openwrt-source-builder-iac/commit/9f9bdfe32b2bd91ee7cd8594e6814dab5cd47291))
* **inventory:** add operator configuration, examples and knob validation ([e45fedb](https://github.com/cwbitz/openwrt-source-builder-iac/commit/e45fedbe3c2105eac9c4a28d372b779a8aba8493))
* **playbooks:** add bootstrap, build, info and maintenance playbooks ([ccb02fd](https://github.com/cwbitz/openwrt-source-builder-iac/commit/ccb02fd12aef00c8a4427be58ecffb47dba0367c))
* **scripts:** add the control-node helper scripts ([ed030d2](https://github.com/cwbitz/openwrt-source-builder-iac/commit/ed030d22854add45bf2b46ed86b49eb030bb68a5))
* **sshd:** add opt-in key-only SSH hardening ([d84e469](https://github.com/cwbitz/openwrt-source-builder-iac/commit/d84e46929ed8400119697506ef2c46ecb616197b))
* **vault:** store connection secrets per machine ([6fdd77c](https://github.com/cwbitz/openwrt-source-builder-iac/commit/6fdd77c053c1557566d262e1893e500c56d4de5b))


### Bug Fixes

* **artifacts:** make the control-node artifact directory self-describing ([6045986](https://github.com/cwbitz/openwrt-source-builder-iac/commit/6045986ced5c055334cabbc10ce02262b8e67400))
* **bootstrap:** derive an unmarked admin hash with the default rounds ([5c262a7](https://github.com/cwbitz/openwrt-source-builder-iac/commit/5c262a790ec4ad0863c635ef4904f33898132d97))
* **bootstrap:** keep the probe credentials out of the change count ([56def90](https://github.com/cwbitz/openwrt-source-builder-iac/commit/56def90667ac846f9bcd24030d00c2b315d45910))
* **build-image:** add cmake, ninja and pkg-config and bump the tag ([8434d92](https://github.com/cwbitz/openwrt-source-builder-iac/commit/8434d92b3efb6a58b36fccd3dc68cfc611f54afd))
* **build-image:** cover the full host tool set and bump the tag ([355138c](https://github.com/cwbitz/openwrt-source-builder-iac/commit/355138c10bef2ffd9be9c7f2b9e4869c36abedd4))
* **build-image:** rebuild a local layer when the project image changes ([8b1654c](https://github.com/cwbitz/openwrt-source-builder-iac/commit/8b1654cba8c263140ea218a8ad9f58dcdeab3d1b))
* **build:** build the images with world ([ac7cff2](https://github.com/cwbitz/openwrt-source-builder-iac/commit/ac7cff2c7b21568da89e9cdb600d9d9aa9a1d1cb))
* **build:** enable the shared ccache through the developer options ([991035a](https://github.com/cwbitz/openwrt-source-builder-iac/commit/991035a6bbb4cd004b4a26ad70c2678dfca17ed5))
* **build:** make the defconfig step reliable and support =n options ([6413da8](https://github.com/cwbitz/openwrt-source-builder-iac/commit/6413da84c77c96f06c6ce9e8a501a5e4a665c128))
* **build:** pass OPENWRT_JOBS to the container as a string ([374b600](https://github.com/cwbitz/openwrt-source-builder-iac/commit/374b600018ebfee618f634a2489d9c274f00c3d9))
* **build:** retry world once when a parallel host tool races its dependency ([c5f3f75](https://github.com/cwbitz/openwrt-source-builder-iac/commit/c5f3f75342d89b75fbd3226fabe68ac6228c6e84))
* **build:** verify the target kernel config, not the toolchain's ([95d367a](https://github.com/cwbitz/openwrt-source-builder-iac/commit/95d367adbb67654af170806b26887e6e74992460))
* **knobs:** accept a build image reference without an explicit tag ([6790d58](https://github.com/cwbitz/openwrt-source-builder-iac/commit/6790d585e8983b1bab70f561240409280b394203))
* **preflight:** require GNU make on the build host ([839c7a9](https://github.com/cwbitz/openwrt-source-builder-iac/commit/839c7a9cbcfba76e988977e057568bf01e1cc3da))
* **preflight:** warn when reported memory throttles the job count ([d589638](https://github.com/cwbitz/openwrt-source-builder-iac/commit/d5896380e4b3f054b0598258b5b84e724c67b66b))
* **privacy:** reject tracked vault backup files ([09e6ce9](https://github.com/cwbitz/openwrt-source-builder-iac/commit/09e6ce96859bce4c7fe5c381f434f7db7a8c0f77))


### Code Refactoring

* **schema:** nest the device profile and pin one build image ([df04690](https://github.com/cwbitz/openwrt-source-builder-iac/commit/df04690840f725deeb48d27d974929cf1757215c))

## Changelog
