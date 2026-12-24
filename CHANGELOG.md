# CHANGELOG


## [2.13.1](https://github.com/IAmTheMitchell/renogy-ble/compare/v2.13.0...v2.13.1) (2026-12-24)


### Bug Fixes

* decode signed Smart Shunt probe temperatures ([#223](https://github.com/IAmTheMitchell/renogy-ble/issues/223)) (@IAmTheMitchell) ([c753053](https://github.com/IAmTheMitchell/renogy-ble/commit/c7530535ab6b01f3be4dd7f86e8461108b5e75e9))

## [2.13.0](https://github.com/IAmTheMitchell/renogy-ble/compare/v2.12.2...v2.13.0) (2026-12-13)


### Features

* add a Smart Shunt notification watchdog ([#222](https://github.com/IAmTheMitchell/renogy-ble/issues/222)) ([a0a397e](https://github.com/IAmTheMitchell/renogy-ble/commit/a0a397e9281ac5fe55198f97ccb58396a2b0a30c))


### Documentation

* add device owner support evidence guide ([#211](https://github.com/IAmTheMitchell/renogy-ble/issues/211)) ([bac51a5](https://github.com/IAmTheMitchell/renogy-ble/commit/bac51a573b9cfb2043f07d7c2185a066a9c5787f))

## [2.12.2](https://github.com/IAmTheMitchell/renogy-ble/compare/v2.12.1...v2.12.2) (2026-11-15)


### Bug Fixes

* apply DCC status-tail handling to G5 models ([#209](https://github.com/IAmTheMitchell/renogy-ble/issues/209)) ([42b4b1a](https://github.com/IAmTheMitchell/renogy-ble/commit/42b4b1a7cafb2db2bf0c2d1ae369ab7962cfe2e2))

## [2.12.1](https://github.com/IAmTheMitchell/renogy-ble/compare/v2.12.0...v2.12.1) (2026-11-15)


### Bug Fixes

* separate DCC combined input power from solar power on RBC30/50 ([#207](https://github.com/IAmTheMitchell/renogy-ble/issues/207)) ([0db1514](https://github.com/IAmTheMitchell/renogy-ble/commit/0db1514a2db4f20861528bdaa13dba7c9afdb2c1))

## [2.12.0](https://github.com/IAmTheMitchell/renogy-ble/compare/v2.11.0...v2.12.0) (2026-10-13)


### Features

* add controller charging settings capabilities ([#191](https://github.com/IAmTheMitchell/renogy-ble/issues/191)) ([876bc64](https://github.com/IAmTheMitchell/renogy-ble/commit/876bc6491129fede1c66a11b034a35db0639f53d))
* add RIV4835 Program 01 output priority ([#190](https://github.com/IAmTheMitchell/renogy-ble/issues/190)) ([941ccb0](https://github.com/IAmTheMitchell/renogy-ble/commit/941ccb008907bd192b05865cdce096ad1261f1d0))

## [2.11.0](https://github.com/IAmTheMitchell/renogy-ble/compare/v2.10.0...v2.11.0) (2026-10-11)


### Features

* add opt-in RIV LCD and raw diagnostics ([#187](https://github.com/IAmTheMitchell/renogy-ble/issues/187)) ([9978e67](https://github.com/IAmTheMitchell/renogy-ble/commit/9978e67ecb45b2ad90727b12dd1a46b941c8ed57))
* centralize advertisement and model identification ([#188](https://github.com/IAmTheMitchell/renogy-ble/issues/188)) ([b4d90d9](https://github.com/IAmTheMitchell/renogy-ble/commit/b4d90d9f9b677cace2ffa36c7f770aa3522745f0))

## [2.10.0](https://github.com/IAmTheMitchell/renogy-ble/compare/v2.9.0...v2.10.0) (2026-10-08)


### Features

* add semantic device settings API ([#185](https://github.com/IAmTheMitchell/renogy-ble/issues/185)) ([d11744e](https://github.com/IAmTheMitchell/renogy-ble/commit/d11744ee752ce440ce77782d29ead95867d22a0c))

## [2.9.0](https://github.com/IAmTheMitchell/renogy-ble/compare/v2.8.0...v2.9.0) (2026-10-07)


### Features

* add buffered Shunt300 notification subscriptions ([#172](https://github.com/IAmTheMitchell/renogy-ble/issues/172)) ([1bacaa1](https://github.com/IAmTheMitchell/renogy-ble/commit/1bacaa17420ae865d1610d3c3340c6503a426572))
* read Communication Hub battery cell telemetry ([#181](https://github.com/IAmTheMitchell/renogy-ble/issues/181)) ([33888e0](https://github.com/IAmTheMitchell/renogy-ble/commit/33888e0b39b3f05a2b17c311fb13c84465207f23))


### Bug Fixes

* recover stale persistent-session GATT cache ([#180](https://github.com/IAmTheMitchell/renogy-ble/issues/180)) ([887cfdf](https://github.com/IAmTheMitchell/renogy-ble/commit/887cfdff7ca0f938bd48cf45527032e6a8b5a4be))

## [2.8.0](https://github.com/IAmTheMitchell/renogy-ble/compare/v2.7.0...v2.8.0) (2026-09-15)


### Features

* read the charge controller's charging parameters and load mode ([#169](https://github.com/IAmTheMitchell/renogy-ble/issues/169)) ([e6e53e1](https://github.com/IAmTheMitchell/renogy-ble/commit/e6e53e1797917cd24df18b144ee181f230ba4c77))


### Bug Fixes

* infer tenth-volt cell scale for legacy BT-TH batteries ([#167](https://github.com/IAmTheMitchell/renogy-ble/issues/167)) ([be34fa5](https://github.com/IAmTheMitchell/renogy-ble/commit/be34fa5da61a5b2ed5c4e4490d6b492e9625f7e4))

## [2.7.0](https://github.com/IAmTheMitchell/renogy-ble/compare/v2.6.1...v2.7.0) (2026-09-10)


### Features

* add RIV4835 Program 28 readback ([#161](https://github.com/IAmTheMitchell/renogy-ble/issues/161)) ([0f07928](https://github.com/IAmTheMitchell/renogy-ble/commit/0f0792834aaabe51d42196ac89309413ea3393a0))


### Bug Fixes

* back off repeated controller metadata timeouts ([#162](https://github.com/IAmTheMitchell/renogy-ble/issues/162)) ([6bca809](https://github.com/IAmTheMitchell/renogy-ble/commit/6bca809d97c0ff40ff0b26b91a680945075604e0))

## [2.6.1](https://github.com/IAmTheMitchell/renogy-ble/compare/v2.6.0...v2.6.1) (2026-09-03)


### Bug Fixes

* recover controller polling after read timeout ([#159](https://github.com/IAmTheMitchell/renogy-ble/issues/159)) ([d7fb366](https://github.com/IAmTheMitchell/renogy-ble/commit/d7fb3666ff4fc4c9def5899e8521aa5af89fd203))

## [2.6.0](https://github.com/IAmTheMitchell/renogy-ble/compare/v2.5.0...v2.6.0) (2026-08-23)


### Features

* expose Communication Hub battery current and power ([#152](https://github.com/IAmTheMitchell/renogy-ble/issues/152)) ([6f9b1e7](https://github.com/IAmTheMitchell/renogy-ble/commit/6f9b1e78e77ce074ca02644359fe7f50c45f01d8))

## [2.5.0](https://github.com/IAmTheMitchell/renogy-ble/compare/v2.4.1...v2.5.0) (2026-08-22)


### Features

* add Communication Hub multi-battery support ([#148](https://github.com/IAmTheMitchell/renogy-ble/issues/148)) ([6c29d56](https://github.com/IAmTheMitchell/renogy-ble/commit/6c29d562b686d935bbb85adc00e892de312e511f))
* add RIV4835CSH1S inverter profile ([#142](https://github.com/IAmTheMitchell/renogy-ble/issues/142)) ([ded72d4](https://github.com/IAmTheMitchell/renogy-ble/commit/ded72d4bc8206d099af6ea7627f34395547b7a8c))
* make failure grace and reconnect interval configurable per device ([#126](https://github.com/IAmTheMitchell/renogy-ble/issues/126)) ([72648f0](https://github.com/IAmTheMitchell/renogy-ble/commit/72648f07a763d5922a111286cce66307b3c797da))
* read REGO inverter charging, solar, and setpoint registers ([#125](https://github.com/IAmTheMitchell/renogy-ble/issues/125)) ([15a3e69](https://github.com/IAmTheMitchell/renogy-ble/commit/15a3e69216afcbacfb7c249eb5063037d5c3d5ea))


### Bug Fixes

* read RNGRBP batteries and scale pro cell voltage as 0.1 V (follow-on to [#120](https://github.com/IAmTheMitchell/renogy-ble/issues/120)) ([#124](https://github.com/IAmTheMitchell/renogy-ble/issues/124)) ([0a11218](https://github.com/IAmTheMitchell/renogy-ble/commit/0a11218368b35b087a23c1db8486b114c158d8fe))
* serve the DCC status tail from dynamic_data on G6 units ([#147](https://github.com/IAmTheMitchell/renogy-ble/issues/147)) ([cf993b3](https://github.com/IAmTheMitchell/renogy-ble/commit/cf993b3d8a50a08ff3dca9dfbaa450f8e108b9e2))


### Performance Improvements

* reuse indexed register parsers ([#141](https://github.com/IAmTheMitchell/renogy-ble/issues/141)) ([1efe2f1](https://github.com/IAmTheMitchell/renogy-ble/commit/1efe2f1ed2409ac130c22497c709e544e98376df))

## [2.4.1](https://github.com/IAmTheMitchell/renogy-ble/compare/v2.4.0...v2.4.1) (2026-08-07)


### Bug Fixes

* declare the DCC status fields under the register that is actually read ([#138](https://github.com/IAmTheMitchell/renogy-ble/issues/138)) ([9854a8d](https://github.com/IAmTheMitchell/renogy-ble/commit/9854a8d632098c319c31e0d2e1664739c94d5835))
* drop the BLE session after a read timeout ([#128](https://github.com/IAmTheMitchell/renogy-ble/issues/128)) ([9eb8f94](https://github.com/IAmTheMitchell/renogy-ble/commit/9eb8f94f3d0235c458231a5d27746f8c81059b0c))
* scale DCC solar cutoff current to amps ([#127](https://github.com/IAmTheMitchell/renogy-ble/issues/127)) ([8a7da97](https://github.com/IAmTheMitchell/renogy-ble/commit/8a7da97908123d6ddcd9e85b6fb4d030c8da479a))


### Documentation

* refresh supported devices and developer guide ([#134](https://github.com/IAmTheMitchell/renogy-ble/issues/134)) ([48171c6](https://github.com/IAmTheMitchell/renogy-ble/commit/48171c6f8690dcb0395fb226a2715291a7fb417d))

## [2.4.0](https://github.com/IAmTheMitchell/renogy-ble/compare/v2.3.1...v2.4.0) (2026-07-23)


### Features

* support RNGPRO-family batteries (e.g. RBT12500LFP-SHBT) ([#120](https://github.com/IAmTheMitchell/renogy-ble/issues/120)) ([6d8caa4](https://github.com/IAmTheMitchell/renogy-ble/commit/6d8caa41fd81505cdc4ff90140811280c4955af8))

## [2.3.1](https://github.com/IAmTheMitchell/renogy-ble/compare/v2.3.0...v2.3.1) (2026-04-19)


### Bug Fixes

* fall back to UUID access for battery BLE handles ([#92](https://github.com/IAmTheMitchell/renogy-ble/issues/92)) ([0e3a055](https://github.com/IAmTheMitchell/renogy-ble/commit/0e3a055d171ae7cc910efc83868e8a5113e40ad8))
* resolve renogy battery polling ([#90](https://github.com/IAmTheMitchell/renogy-ble/issues/90)) ([a0fbe61](https://github.com/IAmTheMitchell/renogy-ble/commit/a0fbe615a132a60ed36cfd9b92611844b41459c4))

## [2.3.0](https://github.com/IAmTheMitchell/renogy-ble/compare/v2.2.2...v2.3.0) (2026-04-03)


### Features

* add Renogy battery BLE support ([#83](https://github.com/IAmTheMitchell/renogy-ble/issues/83)) ([49b6954](https://github.com/IAmTheMitchell/renogy-ble/commit/49b6954a5ee6cabf5a14a86317440814b7f843bf))


### Documentation

* update inverter support docs ([#79](https://github.com/IAmTheMitchell/renogy-ble/issues/79)) ([53b029a](https://github.com/IAmTheMitchell/renogy-ble/commit/53b029a420a27e5e733f7a608dd81fa4be430e7d))

## [2.2.2](https://github.com/IAmTheMitchell/renogy-ble/compare/v2.2.1...v2.2.2) (2026-03-22)


### Bug Fixes

* rewrite inverter read flow ([#66](https://github.com/IAmTheMitchell/renogy-ble/issues/66)) ([f53ba42](https://github.com/IAmTheMitchell/renogy-ble/commit/f53ba42d8b93f5c84b706bd39ebf77ab3b590111))
* validate CRC on Modbus read responses to prevent corrupt sensor values ([#72](https://github.com/IAmTheMitchell/renogy-ble/issues/72)) ([4f867a5](https://github.com/IAmTheMitchell/renogy-ble/commit/4f867a5d6363a2c61e4f072e88eadd13e53487b9))
* validate Modbus read frames before parsing ([#73](https://github.com/IAmTheMitchell/renogy-ble/issues/73)) ([174b591](https://github.com/IAmTheMitchell/renogy-ble/commit/174b591850a25313f0f764b2ac29e365b87e634a))

## [2.2.1](https://github.com/IAmTheMitchell/renogy-ble/compare/v2.2.0...v2.2.1) (2026-03-20)


### Bug Fixes

* avoid cached client for Smart Shunt reads ([#69](https://github.com/IAmTheMitchell/renogy-ble/issues/69)) ([97958c6](https://github.com/IAmTheMitchell/renogy-ble/commit/97958c68db2f2a3e9c76895c218c53288993f88d))

## [2.2.0](https://github.com/IAmTheMitchell/renogy-ble/compare/v2.1.1...v2.2.0) (2026-03-19)


### Features

* add persistent BLE session mode ([#67](https://github.com/IAmTheMitchell/renogy-ble/issues/67)) ([909ffe7](https://github.com/IAmTheMitchell/renogy-ble/commit/909ffe786e27597318e5c70503fe7d0a7674f6a3))

## [2.1.1](https://github.com/IAmTheMitchell/renogy-ble/compare/v2.1.0...v2.1.1) (2026-03-15)


### Bug Fixes

* harden smart shunt live packet parsing ([#61](https://github.com/IAmTheMitchell/renogy-ble/issues/61)) ([2eb1d2a](https://github.com/IAmTheMitchell/renogy-ble/commit/2eb1d2aee7d139a5b35465ea2e9f6746c266a0f6))

## [2.1.0](https://github.com/IAmTheMitchell/renogy-ble/compare/v2.0.0...v2.1.0) (2026-03-15)


### Features

* add Renogy inverter BLE/protocol support ([0bc6799](https://github.com/IAmTheMitchell/renogy-ble/commit/0bc679973b019893b54be9753f7d1729290754a2))

## [2.0.0](https://github.com/IAmTheMitchell/renogy-ble/compare/v1.3.1...v2.0.0) (2026-03-12)


### ⚠ BREAKING CHANGES

* require Python 3.14 ([#55](https://github.com/IAmTheMitchell/renogy-ble/issues/55))

### Features

* require Python 3.14 ([#55](https://github.com/IAmTheMitchell/renogy-ble/issues/55)) ([245b006](https://github.com/IAmTheMitchell/renogy-ble/commit/245b0066a0a045e242d7021f8479ff16e95c9ee3))


### Bug Fixes

* relax the bleak-retry-connector version requirement to be compatible with Home Assistant 2026.3.0 ([#56](https://github.com/IAmTheMitchell/renogy-ble/issues/56)) ([e8b9297](https://github.com/IAmTheMitchell/renogy-ble/commit/e8b9297c28b699a10c7c6b5d3b99fc776f9b85eb))
* rerun prerelease on release please updates ([#53](https://github.com/IAmTheMitchell/renogy-ble/issues/53)) ([3892614](https://github.com/IAmTheMitchell/renogy-ble/commit/38926149753eb05d87c5b6dee26d0c942713925f))

## [1.3.1](https://github.com/IAmTheMitchell/renogy-ble/compare/v1.3.0...v1.3.1) (2026-03-11)


### Bug Fixes

* split shunt energy into charged and discharged totals ([#51](https://github.com/IAmTheMitchell/renogy-ble/issues/51)) ([448d2ff](https://github.com/IAmTheMitchell/renogy-ble/commit/448d2ffe7474931b4a16e586a8efb88aea3d1a88))

## [1.3.0](https://github.com/IAmTheMitchell/renogy-ble/compare/v1.2.1...v1.3.0) (2026-03-10)


### Features

* add Smart Shunt payload parsing functionality ([#38](https://github.com/IAmTheMitchell/renogy-ble/issues/38)) ([5d8aaf4](https://github.com/IAmTheMitchell/renogy-ble/commit/5d8aaf43f53f3939a2e6ae51338b3d0a8ed09713))


### Documentation

* add contributing guidelines for the project ([829b08d](https://github.com/IAmTheMitchell/renogy-ble/commit/829b08db221cf6a6b97a10168af106025a993bb4))
* add contributing guidelines for the project ([647399d](https://github.com/IAmTheMitchell/renogy-ble/commit/647399de628d5b2f6e8b3a58775779e829b60d84))
* move CONTRIBUTING.md ([c7ea98c](https://github.com/IAmTheMitchell/renogy-ble/commit/c7ea98c9dc72754f1da74ea95ebb9cef83fb0dd4))

## [1.2.1](https://github.com/IAmTheMitchell/renogy-ble/compare/v1.2.0...v1.2.1) (2026-02-10)


### Bug Fixes

* ensure proper client disconnection in RenogyBleClient methods ([#33](https://github.com/IAmTheMitchell/renogy-ble/issues/33)) ([4513b56](https://github.com/IAmTheMitchell/renogy-ble/commit/4513b56070abf8b920a17b7f827a451ab5b61a8d))

## [1.2.0](https://github.com/IAmTheMitchell/renogy-ble/compare/v1.1.0...v1.2.0) (2026-01-24)


### Features

* turn controller load on/off ([#20](https://github.com/IAmTheMitchell/renogy-ble/issues/20)) ([7ce7666](https://github.com/IAmTheMitchell/renogy-ble/commit/7ce76663de58c077952ac71392284068f4b81fa9))

## [1.1.0](https://github.com/IAmTheMitchell/renogy-ble/compare/v1.0.2...v1.1.0) (2026-01-15)


### Features

* add DC-DC charger (DCC) support ([#24](https://github.com/IAmTheMitchell/renogy-ble/issues/24)) ([5155299](https://github.com/IAmTheMitchell/renogy-ble/commit/51552997b2f359bd2218775864b744c4f1e7c1ed))

## [1.0.2](https://github.com/IAmTheMitchell/renogy-ble/compare/v1.0.1...v1.0.2) (2026-01-08)


### Bug Fixes

* handle negative temps in parser ([#16](https://github.com/IAmTheMitchell/renogy-ble/issues/16)) ([8be77e3](https://github.com/IAmTheMitchell/renogy-ble/commit/8be77e3cdf871142009aa30950ab3c97864ba350))

## [1.0.1](https://github.com/IAmTheMitchell/renogy-ble/compare/v1.0.0...v1.0.1) (2026-01-08)


### Bug Fixes

* support bleak 2.0.0+ ([#17](https://github.com/IAmTheMitchell/renogy-ble/issues/17)) ([a6c8df3](https://github.com/IAmTheMitchell/renogy-ble/commit/a6c8df396b76dd12d6e96b8dee15bc2dab075910))

## [1.0.0](https://github.com/IAmTheMitchell/renogy-ble/compare/v0.2.2...v1.0.0) (2026-01-01)


### ⚠ BREAKING CHANGES

* migrate Bluetooth logic to library ([#12](https://github.com/IAmTheMitchell/renogy-ble/issues/12))

### Features

* migrate Bluetooth logic to library ([#12](https://github.com/IAmTheMitchell/renogy-ble/issues/12)) ([e9f1681](https://github.com/IAmTheMitchell/renogy-ble/commit/e9f1681e066853f4a74e2c2ea4584da8bf88f4da))


### Miscellaneous Chores

* release 1.0.0 ([2cf808b](https://github.com/IAmTheMitchell/renogy-ble/commit/2cf808b659874e3f5e266c474780fe4a409ee267))

## [0.2.2](https://github.com/IAmTheMitchell/renogy-ble/compare/v0.2.1...v0.2.2) (2025-12-13)


### Bug Fixes

* support signed integers for temperatures ([03cb4cf](https://github.com/IAmTheMitchell/renogy-ble/commit/03cb4cfc4204fee76f9c5930c6285f4bc08b155b))


### Documentation

* add AGENTS.md ([1994ef9](https://github.com/IAmTheMitchell/renogy-ble/commit/1994ef9b1185d41165db6d623d5f7a56de428ba0))
* update readme ci labels ([d25675a](https://github.com/IAmTheMitchell/renogy-ble/commit/d25675a6ab2f4791c10c2ff30223b0de9706bdda))

## v0.2.1 (2025-04-02)

### Bug Fixes

- Configure semantic release
  ([`0accb9a`](https://github.com/IAmTheMitchell/renogy-ble/commit/0accb9a87e6444dc05e2db0dfecde807a3619b10))


## v0.2.0 (2025-04-02)

### Chores

- Add CI for python tests
  ([`697f479`](https://github.com/IAmTheMitchell/renogy-ble/commit/697f479048a3db83243fbcd2f9eab670c1b4c96a))

- Add ci to automate releases
  ([`2569b7c`](https://github.com/IAmTheMitchell/renogy-ble/commit/2569b7c4cf91043eb384091cb2159b732bb09f00))

- Test python 3.13
  ([`700484d`](https://github.com/IAmTheMitchell/renogy-ble/commit/700484d0f1e23bc114c11b417dae172ee7198b6f))

### Features

- Support charge controllers
  ([`17d31c6`](https://github.com/IAmTheMitchell/renogy-ble/commit/17d31c6869d2dbe35e4517cd2c84e72f319c05b4))


## v0.1.3 (2025-03-19)


## v0.1.2 (2025-03-19)
