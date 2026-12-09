# Changelog

All notable changes to this project will be documented in this file. See [standard-version](https://github.com/conventional-changelog/standard-version) for commit guidelines.

### [5.2.2](https://github.com/UN-OCHA/tools-snap-service/compare/v5.1.4...v5.2.2) (2026-12-09)


### Bug Fixes

* chore(deps-dev): Bump cross-spawn from 7.0.6 to 7.1.2 ([PR 332](https://github.com/UN-OCHA/tools-snap-service/pull/332))
* chore(deps): Bump minimatch from 11.0.4 to 11.0.10 ([PR 331](https://github.com/UN-OCHA/tools-snap-service/pull/331))
* chore(deps): Bump glob from 14.0.2 to 14.0.6 ([PR 330](https://github.com/UN-OCHA/tools-snap-service/pull/330))
* **security:** Bump puppeteer to v26.0.0. ([75ecd8f](https://github.com/UN-OCHA/tools-snap-service/commit/75ecd8f56f81ce8be1e1b89fc2735addab936923))
* **security:** Run `npm audit fix` locally for glob. ([d4ad95e](https://github.com/UN-OCHA/tools-snap-service/commit/d4ad95e25a75952ceb27af0423c9d745d24df34b))


### [5.2.1](https://github.com/UN-OCHA/tools-snap-service/compare/v5.1.4...v5.2.1) (2026-11-16)

* **security:** Bump yaml-js and pm2. ([cc66389](https://github.com/UN-OCHA/tools-snap-service/commit/cc66389e1a36d33c996de3777b4cc631391874f5))

### Bug Fixes

* **security:** Bump puppeteer to 25.16.0, the current release. ([1306d31](https://github.com/UN-OCHA/tools-snap-service/commit/1306d31f12c2259e2658ff677927362a81188b79))

### [5.2.0](https://github.com/UN-OCHA/tools-snap-service/compare/v5.1.5...v5.2.0) (2026-11-16)


### Bug Fixes

* **security:** Re-build the service after bumping the base docker image to 24.22.3 ([6d3ad95](https://github.com/UN-OCHA/tools-snap-service/commit/6d3ad95ee5abfbf4e06c70d79b98dbe11d6110b7))

### [5.1.5](https://github.com/UN-OCHA/tools-snap-service/compare/v5.1.4...v5.1.5) (2026-11-08)


### Bug Fixes

* **security:** Bump puppeteer to 25.16.0, the current release. ([980450e](https://github.com/UN-OCHA/tools-snap-service/commit/980450e56d796c57d2396b951dbd5ae31c57f441))

* chore(deps): bump qs from 6.16.0 to 6.17.1 ([80e57b9](https://github.com/UN-OCHA/tools-snap-service/commit/80e57b90c257a8a7582244a151dd07431c7bc322))
* chore(deps): bump follow-redirects from 1.16.0 to 1.16.3 ([5ff6f62](https://github.com/UN-OCHA/tools-snap-service/commit/5ff6f62c9461595679cd564d080c86e44ed6955c))
* chore(deps): bump body-parser from 2.3.0 to 2.4.0 ([6e73073](https://github.com/UN-OCHA/tools-snap-service/commit/6e73073b15a62b7c10cb3f291ed6af000ddd162d))

### [5.1.4](https://github.com/UN-OCHA/tools-snap-service/compare/v5.1.2...v5.1.4) (2026-10-12)


### Bug Fixes

* **bug:** Drop the `url` import, now that the debug uses `new URL()` to dump the parms to log. ([b44deb4](https://github.com/UN-OCHA/tools-snap-service/commit/b44deb408ec64d31c8543be98f17613042fbfbd4))
* **bug:** The `image-size` API has changed bwteeen v0 and v2 🤣. Do as the docs say. ([a77d964](https://github.com/UN-OCHA/tools-snap-service/commit/a77d96459975fa65e95e8589776b4a4efcd884ae))

### [5.1.3](https://github.com/UN-OCHA/tools-snap-service/compare/v5.1.2...v5.1.3) (2026-10-12)


### Bug Fixes

* **security:** Security updates for moment, image-size, ip-address and pm2. ([df400b9](https://github.com/UN-OCHA/tools-snap-service/commit/df400b9d78cc8e542c5aa55f55085fa6fbb0a7c7))

### [5.1.2](https://github.com/UN-OCHA/tools-snap-service/compare/v5.1.0...v5.1.2) (2026-09-08)


### Bug Fixes

* **bug:** Use conditional sub-property checks because express 5.2.1 changes how qs and body args are parsed. ([1ab6468](https://github.com/UN-OCHA/tools-snap-service/commit/1ab6468aaa8b82e756b7514c38ecf001097173fa))
* **security:** Bump puppeteer to the current release. ([a76ecf0](https://github.com/UN-OCHA/tools-snap-service/commit/a76ecf04e8f37be2d9368a700a70ec86d788cf9a))
* **security:** Use npn audit fix to bump pakcages with fixes. ([a2acbd5](https://github.com/UN-OCHA/tools-snap-service/commit/a2acbd54e74952b58e06d08a723885a938a53a38))
* **tests:** Bump the eslint config to not whine about optional chaining. ([1e617bc](https://github.com/UN-OCHA/tools-snap-service/commit/1e617bcfa21191fe04dec99f7ca2a508f5440eda))

### [5.1.1](https://github.com/UN-OCHA/tools-snap-service/compare/v5.1.0...v5.1.1) (2026-09-08)


### Bug Fixes

* **security:** Bump puppeteer to the current release. ([a76ecf0](https://github.com/UN-OCHA/tools-snap-service/commit/a76ecf04e8f37be2d9368a700a70ec86d788cf9a))
* **security:** Use npn audit fix to bump pakcages with fixes. ([a2acbd5](https://github.com/UN-OCHA/tools-snap-service/commit/a2acbd54e74952b58e06d08a723885a938a53a38))

## [5.1.0](https://github.com/UN-OCHA/tools-snap-service/compare/v5.0.0...v5.1.0) (2026-08-06)


### Features

* Use federated auth for AWS services. ([348dc74](https://github.com/UN-OCHA/tools-snap-service/commit/348dc74c4276830092e1b049ccb164735f863ff9))


### Bug Fixes

* **security:** Bump puppeteer to the current version, to match chrome. ([1ea534a](https://github.com/UN-OCHA/tools-snap-service/commit/1ea534a27117ccfe4f41576ab5b6e605e1fd77c3))
* **security:** Update packages with securty issues via `npm audit`. ([1009732](https://github.com/UN-OCHA/tools-snap-service/commit/1009732437dadfccb6688776c677b7a27277db30))

## [5.0.0](https://github.com/UN-OCHA/tools-snap-service/compare/v4.12.2...v5.0.0) (2026-07-01)


### Features

* Enable WebGL so we may render mapbox-gl maps. ([c2d2fe9](https://github.com/UN-OCHA/tools-snap-service/commit/c2d2fe9d6b26c604126de32bd5345b7e88ff40ea))


### Bug Fixes

* **security:** Bump puppeteer to cover current chome versions. ([028b109](https://github.com/UN-OCHA/tools-snap-service/commit/028b109ccef2ead370bf969461941bddddea5d5e))
* **security:** Run `npm audit` to update all packages with fixable security issues. ([9ead03b](https://github.com/UN-OCHA/tools-snap-service/commit/9ead03bec34f7fef815920eb81106fec475bbe79))

### [4.12.2](https://github.com/UN-OCHA/tools-snap-service/compare/v4.12.0...v4.12.2) (2026-06-04)


### Bug Fixes

* **bug:** Ensure we skip *ALL* browser downloads by puppeteer. ([7eecf28](https://github.com/UN-OCHA/tools-snap-service/commit/7eecf282612b7cdd2209e46463d1f05b9aacff5f))
* **security:** Bump puppeteer to support the latest recommended chrome browser. ([1284a58](https://github.com/UN-OCHA/tools-snap-service/commit/1284a58e56a94c76a05bf6b9dead6374d8246c1d))
* **security:** Run `apm audit fix` to auto-apply security fixes. ([80c919a](https://github.com/UN-OCHA/tools-snap-service/commit/80c919a47151ad56f7877755f6ed8e941884fd0e))

## [4.12.0](https://github.com/UN-OCHA/tools-snap-service/compare/v4.11.1...v4.12.0) (2026-05-05)

### Breaking

* **security:** A pm2 update removed support for node <= v16.0.0.

### Bug Fixes

* **security:** Bump basic-ftp and follow-redirect via npm audit. ([9a3324a](https://github.com/UN-OCHA/tools-snap-service/commit/9a3324a44eb8d92703ebe10075956b0a808c398e))
* **security:** Bump pm2 to the next major release. ([edd4e31](https://github.com/UN-OCHA/tools-snap-service/commit/edd4e31ae62acbd77fd2f8fe520747c18c92c79d))
* **security:** Bump puppeteer to 24.42.0 to match the current browser. ([8ae5370](https://github.com/UN-OCHA/tools-snap-service/pull/292/commits/8ae53700ea3594056f100d1e9f096f98e4f3cd2f))


## [4.11.0](https://github.com/UN-OCHA/tools-snap-service/compare/v4.10.0...v4.11.0) (2026-03-09)

### Bug Fixes

* **security:** Bump puppeteer to 24.38.0 to be the latest stable and match the current browser. ([0f204bd](https://github.com/UN-OCHA/tools-snap-service/commit/0f204bd439ef91adb8d8df2691dda532ae7244ac))
* **security:** Run `npm audit fix` to catch low-hanging ducks. ([3eda16d](https://github.com/UN-OCHA/tools-snap-service/commit/3eda16d9aad8b18d26434ffba2a45257ba452322))

## [4.10.0](https://github.com/UN-OCHA/tools-snap-service/compare/v4.7.0...v4.10.0) (2026-02-08)


### Features

* **security:** Bump the docker image to nodejs 24 / Trixie. ([45fab4a](https://github.com/UN-OCHA/tools-snap-service/commit/45fab4a71b45caba4b519916950450e57ff774ec))


### Bug Fixes

* **security:** Bump lodash. ([59bc91d](https://github.com/UN-OCHA/tools-snap-service/commit/59bc91d05bb436cabb2fa8647cc695b94448d62a))
* **security:** Bump packages with CVEs. ([7a08eb7](https://github.com/UN-OCHA/tools-snap-service/commit/7a08eb7cff6854636d84ad87f93ecc157e5d83bc))
* **security:** Bump puppeteer to 24.34.0. ([3df2976](https://github.com/UN-OCHA/tools-snap-service/commit/3df297691534615456a277ec4b7636c9da424839))
* **security:** Bump puppeteer to the current release. ([a46961f](https://github.com/UN-OCHA/tools-snap-service/commit/a46961f4e4157e66e019a24673b6167e75c4ee21))

## [4.9.0](https://github.com/UN-OCHA/tools-snap-service/compare/v4.7.0...v4.9.0) (2026-02-08)


### Features

* **security:** Bump the docker image to nodejs 24 / Trixie. ([45fab4a](https://github.com/UN-OCHA/tools-snap-service/commit/45fab4a71b45caba4b519916950450e57ff774ec))


### Bug Fixes

* **security:** Bump lodash. ([59bc91d](https://github.com/UN-OCHA/tools-snap-service/commit/59bc91d05bb436cabb2fa8647cc695b94448d62a))
* **security:** Bump packages with CVEs. ([7a08eb7](https://github.com/UN-OCHA/tools-snap-service/commit/7a08eb7cff6854636d84ad87f93ecc157e5d83bc))
* **security:** Bump puppeteer to 24.34.0. ([3df2976](https://github.com/UN-OCHA/tools-snap-service/commit/3df297691534615456a277ec4b7636c9da424839))
* **security:** Bump puppeteer to the current release. ([a46961f](https://github.com/UN-OCHA/tools-snap-service/commit/a46961f4e4157e66e019a24673b6167e75c4ee21))

## [4.8.0](https://github.com/UN-OCHA/tools-snap-service/compare/v4.7.0...v4.8.0) (2026-01-07)


### Features

* **security:** Bump the docker image to nodejs 24 / Trixie. ([45fab4a](https://github.com/UN-OCHA/tools-snap-service/commit/45fab4a71b45caba4b519916950450e57ff774ec))


### Bug Fixes

* **security:** Bump packages with CVEs. ([7a08eb7](https://github.com/UN-OCHA/tools-snap-service/commit/7a08eb7cff6854636d84ad87f93ecc157e5d83bc))
* **security:** Bump puppeteer to 24.34.0. ([3df2976](https://github.com/UN-OCHA/tools-snap-service/commit/3df297691534615456a277ec4b7636c9da424839))

## [4.7.0](https://github.com/UN-OCHA/tools-snap-service/compare/v4.6.0...v4.7.0) (2025-12-02)

### Bug Fixes

* **chore:** Bump puppeteer to the current release, 24.31.0. ([47e5e94](https://github.com/UN-OCHA/tools-snap-service/commit/47e5e948325e96ff77b07908bd58232ddb9155e9))
* **security:** Updated versions of express and js-yaml. ([fd3f320](https://github.com/UN-OCHA/tools-snap-service/pull/267/commits/fd3f320979faa31d89c51841577d09073ecc095c))

## [4.6.0](https://github.com/UN-OCHA/tools-snap-service/compare/v4.5.0...v4.6.0) (2025-11-05)


### Bug Fixes

* **security:** Bump puppeteer to the current stable release and thus Chrome too. ([f7d5505](https://github.com/UN-OCHA/tools-snap-service/pull/265/commits/f7d5505ed1107b7fb5d3454f5e0275fde50033a8))
* **security:** Bump validator to 13.15.20. ([b892e39](https://github.com/UN-OCHA/tools-snap-service/pull/265/commits/b892e39de198c8cd345d9db92b9252a38b5c7cbb))


## [4.5.0](https://github.com/UN-OCHA/tools-snap-service/compare/v4.3.0...v4.5.0) (2025-10-09)


### Features

* Return an API error (502) if the page requested did not return HTTP OK. ([855787d](https://github.com/UN-OCHA/tools-snap-service/commit/855787df94ac0fbf031f739977b6b078de3811cf))
* Return error 400 when the specified selector is not found. ([665552f](https://github.com/UN-OCHA/tools-snap-service/commit/665552fab4f36ea8e1110534b1c66d7393538298))


### Bug Fixes

* **chore:** Comment too long. ([f9e658d](https://github.com/UN-OCHA/tools-snap-service/commit/f9e658d248d02745931475ad100bcac34e27eea9))
* Ensure all error JSON blobs have a `status` property, so the Drupal module can use it. ([e9b773b](https://github.com/UN-OCHA/tools-snap-service/commit/e9b773ba0bac2d926c9453fdfd5823b408c67785))
* **security:** Bump puppeteer to the current stable release and thus Chrome too. ([5cc683b](https://github.com/UN-OCHA/tools-snap-service/commit/5cc683bf7b04f322eefc3e64022a643521af826b))

## [4.4.0](https://github.com/UN-OCHA/tools-snap-service/compare/v4.3.0...v4.4.0) (2025-09-08)


### Features

* Return an API error (502) if the page requested did not return HTTP OK. ([855787d](https://github.com/UN-OCHA/tools-snap-service/commit/855787df94ac0fbf031f739977b6b078de3811cf))
* Return error 400 when the specified selector is not found. ([665552f](https://github.com/UN-OCHA/tools-snap-service/commit/665552fab4f36ea8e1110534b1c66d7393538298))


### Bug Fixes

* **chore:** Comment too long. ([f9e658d](https://github.com/UN-OCHA/tools-snap-service/commit/f9e658d248d02745931475ad100bcac34e27eea9))
* **chore:** Ensure all error JSON blobs have a `status` property, so the Drupal module can use it. ([e9b773b](https://github.com/UN-OCHA/tools-snap-service/commit/e9b773ba0bac2d926c9453fdfd5823b408c67785))
* **security:** brace-expansion Regular Expression Denial of Service vulnerability - https://github.com/advisories/GHSA-v6h2-p8h4-qcjw ([fe294bb](https://github.com/UN-OCHA/tools-snap-service/commit/fe294bbd6c37973913920af231a917220de9a6e0))
* **security:** Update Chromium/puppeteer to the current stable releases. ([757fa9e](https://github.com/UN-OCHA/tools-snap-service/commit/757fa9e8a946bbf62ceb9b310533dfea03347d36))
* **security:** Update Puppeteer and Chrome. ([f0b3844](https://github.com/UN-OCHA/tools-snap-service/commit/f0b3844f0219c067c4243ef114e3a40cf3ca5686))

## [4.3.0](https://github.com/UN-OCHA/tools-snap-service/compare/v4.1.2...v4.3.0) (2025-07-08)

### Breaking Changes

* **security:** pm2 Regular Expression Denial of Service vulnerability - https://github.com/advisories/GHSA-x5gf-qvw8-r2rm ([1284a59](https://github.com/UN-OCHA/tools-snap-service/commit/1284a59b017aa442b58bf8339ce2d4d91ce0683f))


### Features

* Add JPG and WEBP as output formats. ([c969f1f](https://github.com/UN-OCHA/tools-snap-service/commit/c969f1fc0b359b7c6692b91089daa637e46afb8e))


### Bug Fixes

* **security:** brace-expansion Regular Expression Denial of Service vulnerability - https://github.com/advisories/GHSA-v6h2-p8h4-qcjw ([fe294bb](https://github.com/UN-OCHA/tools-snap-service/commit/fe294bbd6c37973913920af231a917220de9a6e0))
* **security:** pm2 Regular Expression Denial of Service vulnerability - https://github.com/advisories/GHSA-x5gf-qvw8-r2rm ([1284a59](https://github.com/UN-OCHA/tools-snap-service/commit/1284a59b017aa442b58bf8339ce2d4d91ce0683f))
* **security:** Update Chromium/puppeteer to the current stable releases. ([757fa9e](https://github.com/UN-OCHA/tools-snap-service/commit/757fa9e8a946bbf62ceb9b310533dfea03347d36))
* **security:** Update Puppeteer and Chrome. ([f0b3844](https://github.com/UN-OCHA/tools-snap-service/commit/f0b3844f0219c067c4243ef114e3a40cf3ca5686))



## [4.2.0](https://github.com/UN-OCHA/tools-snap-service/compare/v4.1.2...v4.2.0) (2025-06-05)


### Features

* Add JPG and WEBP as output formats. ([c969f1f](https://github.com/UN-OCHA/tools-snap-service/commit/c969f1fc0b359b7c6692b91089daa637e46afb8e))

### Bug Fixes

* **security:** Update Chromium/puppeteer to the current stable releases. ([757fa9e](https://github.com/UN-OCHA/tools-snap-service/commit/757fa9e8a946bbf62ceb9b310533dfea03347d36))
* **security:** Update Puppeteer and Chrome. ([f0b3844](https://github.com/UN-OCHA/tools-snap-service/commit/f0b3844f0219c067c4243ef114e3a40cf3ca5686))

### Chores

* Remove unused elastic apm code.

### [4.1.6](https://github.com/UN-OCHA/tools-snap-service/compare/v4.1.2...v4.1.6) (2025-05-05)


### Bug Fixes

* **security:** Update Chromium/puppeteer to the current stable releases. ([757fa9e](https://github.com/UN-OCHA/tools-snap-service/commit/757fa9e8a946bbf62ceb9b310533dfea03347d36))

### [4.1.5](https://github.com/UN-OCHA/tools-snap-service/compare/v4.1.4...v4.1.5) (2025-04-07)

* Bump puppeteer (and thus chrome) to the current release.

### [4.1.4](https://github.com/UN-OCHA/tools-snap-service/compare/v4.1.0...v4.1.4) (2025-03-11)


### Bug Fixes

* **security:** Bump `cookie` which is a depend of elastic-apm-node. ([74dae63](https://github.com/UN-OCHA/tools-snap-service/commit/74dae63ec3c2e73fb7bb74a73f52ec98df9283a3))
* **security:** Bump puppeteer (and thus chrome) to the current release. ([74f0483](https://github.com/UN-OCHA/tools-snap-service/commit/74f04839ac8b4cb895e2e478af29e24fcf39df14))
* **tests:** These exceptions are not needed with the new (current) eslint. ([7227d8f](https://github.com/UN-OCHA/tools-snap-service/commit/7227d8fdebd6930abe0634c9548b34d3470f165d))

### [4.1.3](https://github.com/UN-OCHA/tools-snap-service/compare/v4.1.2...v4.1.3) (2025-01-28)

### Security

* Bump puppeteer (and thus chrome) to the current release.
* fix(security:) Bump dependencies for security fixes.
  - path-to-regexp  <0.1.12
  - systeminformation  <=5.23.6

### [4.1.2](https://github.com/UN-OCHA/tools-snap-service/compare/v4.1.1...v4.1.2) (2025-01-09)


### Bug Fixes

* Add (but comment) the command needed to install the browser on ARM hardware. ([c8a4495](https://github.com/UN-OCHA/tools-snap-service/commit/c8a449556469151316fcef85923441e7f03d1df2))
* Amend the changelog with the previous release info. ([63050da](https://github.com/UN-OCHA/tools-snap-service/commit/63050da5cf137d8bc7210441d4bed3923b59a41e))
* **doc:** Mention the ALLOWED_HOSTNAMES env var, which is useful. ([9a427f0](https://github.com/UN-OCHA/tools-snap-service/commit/9a427f00bf75ec3d8beff8751c6aa811a96f95dc))
* **doc:** Switch the ISO 216 paper size units to sensible ones. ([d6e8c7c](https://github.com/UN-OCHA/tools-snap-service/commit/d6e8c7cd86775f518d4ef54053adf9f313438fd4))
* **security:** Bump `cookie` which is a depend of elastic-apm-node. ([74dae63](https://github.com/UN-OCHA/tools-snap-service/commit/74dae63ec3c2e73fb7bb74a73f52ec98df9283a3))
* **security:** Bump puppeteer (and thus chrome) to the current release. ([74f0483](https://github.com/UN-OCHA/tools-snap-service/commit/74f04839ac8b4cb895e2e478af29e24fcf39df14))
* **tests:** These exceptions are not needed with the new (current) eslint. ([7227d8f](https://github.com/UN-OCHA/tools-snap-service/commit/7227d8fdebd6930abe0634c9548b34d3470f165d))

### [4.1.1](https://github.com/UN-OCHA/tools-snap-service/compare/v4.0.0...v4.1.1) (2024-09-26)

### Bug Fixes

* Add (but comment) the command needed to install the browser on ARM hardware. ([c8a4495](https://github.com/UN-OCHA/tools-snap-service/commit/c8a449556469151316fcef85923441e7f03d1df2))chore(version): Set the version in package(-lock).json to the actual version.

### Security

* Bump puppeteer (and thus chrome) to the current release.
* fix(security:) Bump dependencies for security fixes.
  - body-parser  <1.20.3
  - path-to-regexp  <0.1.10
  - send  <0.19.0

## [4.1.0](https://github.com/UN-OCHA/tools-snap-service/compare/v4.0.1...v4.1.0) (2024-07-31)

## Features

* wrap our cleanup in a finally block so it always runs ([0e668ea](https://github.com/UN-OCHA/tools-snap-service/commit/0e668eac1c862f0cda8a0c3e1c031100b94d0310))

### Bug Fixes

* Add (but comment) the command needed to install the browser on ARM hardware. ([c8a4495](https://github.com/UN-OCHA/tools-snap-service/commit/c8a449556469151316fcef85923441e7f03d1df2))
* Amend the changelog with the previous release info. ([63050da](https://github.com/UN-OCHA/tools-snap-service/commit/63050da5cf137d8bc7210441d4bed3923b59a41e))
* catch Chromium timeout errors too ([1187075](https://github.com/UN-OCHA/tools-snap-service/commit/11870759e13c17a3d6a2d7a6e4b0a98d92b66121))
* **doc:** Mention the ALLOWED_HOSTNAMES env var, which is useful. ([9a427f0](https://github.com/UN-OCHA/tools-snap-service/commit/9a427f00bf75ec3d8beff8751c6aa811a96f95dc))
* **doc:** Switch the ISO 216 paper size units to sensible ones. ([d6e8c7c](https://github.com/UN-OCHA/tools-snap-service/commit/d6e8c7cd86775f518d4ef54053adf9f313438fd4))
* enforce required service param ([0521944](https://github.com/UN-OCHA/tools-snap-service/commit/05219442e3b164274529cd87f413328dbce5439a))
* opt-in to new headless behavior ([e892b9a](https://github.com/UN-OCHA/tools-snap-service/commit/e892b9a3d8b8b0625c0bb00323f05150cf199d33))
* **security:** update Chromium/puppeteer ([b277343](https://github.com/UN-OCHA/tools-snap-service/commit/b2773433b962ab526b931212900e7a2d70a17c6f))
* **security:** update Chromium/puppeteer ([41b80a5](https://github.com/UN-OCHA/tools-snap-service/commit/41b80a595f26ba8d592de5634cbcadc40c260dd8))
* **security:** update Chromium/puppeteer ([cfd22a0](https://github.com/UN-OCHA/tools-snap-service/commit/cfd22a0c1d1f2320c9957f4c3e0202dfd0cb5989))
* **security:** update Chromium/puppeteer ([e78e846](https://github.com/UN-OCHA/tools-snap-service/commit/e78e84642215918ef726f21d16e299503170a42c))
* **security:** update Puppeteer ([a67f5e0](https://github.com/UN-OCHA/tools-snap-service/commit/a67f5e0fbcbaf03ecf6bc20414cc384c61779f9e))

## [4.0.1](https://github.com/UN-OCHA/tools-snap-service/compare/v4.0.0...v4.0.1) (2024-06-13)

### Updates

* chore: Update all the things, but specifically puppeteer (and thus chrome) by @cafuego in #222
* fix(doc): Switch the ISO 216 paper size units to sensible ones. by @cafuego in #223
* chore: Bump the actions used to current versions, so they are on a supported node version. by @cafuego in #225


## [4.0.0](https://github.com/UN-OCHA/tools-snap-service/compare/v3.3.0...v4.0.0) (2024-04-08)


### ⚠ BREAKING CHANGES

* `service` parameter is now required for all requests to `/snap` - SNAP-76

### Features

* Maintain the puppeteeer browser path override, so we can run with chromium or firefox on ARM hardware ([9a73862](https://github.com/UN-OCHA/tools-snap-service/commit/9a73862c374aa6fea44dc6938675248dd2545bdd))

### Bug Fixes

* catch Chromium timeout errors too ([1187075](https://github.com/UN-OCHA/tools-snap-service/commit/11870759e13c17a3d6a2d7a6e4b0a98d92b66121))
* enforce required service param ([0521944](https://github.com/UN-OCHA/tools-snap-service/commit/05219442e3b164274529cd87f413328dbce5439a))
* **security:** update Chromium/puppeteer ([b277343](https://github.com/UN-OCHA/tools-snap-service/commit/b2773433b962ab526b931212900e7a2d70a17c6f))


## [3.3.0](https://github.com/UN-OCHA/tools-snap-service/compare/v3.2.9...v3.3.0) (2024-02-26)


### Features

* wrap our cleanup in a finally block so it always runs ([0e668ea](https://github.com/UN-OCHA/tools-snap-service/commit/0e668eac1c862f0cda8a0c3e1c031100b94d0310))


### Bug Fixes

* **security:** update Chromium/puppeteer ([41b80a5](https://github.com/UN-OCHA/tools-snap-service/commit/41b80a595f26ba8d592de5634cbcadc40c260dd8))

## [3.2.9](https://github.com/UN-OCHA/tools-snap-service/compare/v3.2.8...v3.2.9) (2024-01-15)

### Bug Fixes

* **security:** update Chromium/puppeteer


## [3.2.8](https://github.com/UN-OCHA/tools-snap-service/compare/v3.2.7...v3.2.8) (2023-12-04)


### Bug Fixes

* **security:** update Chromium/puppeteer ([cfd22a0](https://github.com/UN-OCHA/tools-snap-service/commit/cfd22a0c1d1f2320c9957f4c3e0202dfd0cb5989))

## [3.2.7](https://github.com/UN-OCHA/tools-snap-service/compare/v3.2.6...v3.2.7) (2023-10-23)


### Bug Fixes

* **security:** update Chromium/puppeteer ([e78e846](https://github.com/UN-OCHA/tools-snap-service/commit/e78e84642215918ef726f21d16e299503170a42c))

## [3.2.6](https://github.com/UN-OCHA/tools-snap-service/compare/v3.2.5...v3.2.6) (2023-10-17)

* **security:** updates to node.js, Chromium, Puppeteer


## [3.2.5](https://github.com/UN-OCHA/tools-snap-service/compare/v3.2.4...v3.2.5) (2023-09-18)

### Bug Fixes

* **security:** updates to node.js, Chromium, Puppeteer, semver, elastic-apm-node
* opt-in to new headless behavior ([e892b9a](https://github.com/UN-OCHA/tools-snap-service/commit/e892b9a3d8b8b0625c0bb00323f05150cf199d33))


## [3.2.4](https://github.com/UN-OCHA/tools-snap-service/compare/v3.2.3...v3.2.4) (2023-07-31)

### Bug Fixes

* **security:** update Puppeteer ([a67f5e0](https://github.com/UN-OCHA/tools-snap-service/commit/a67f5e0fbcbaf03ecf6bc20414cc384c61779f9e))


## [3.2.3](https://github.com/UN-OCHA/tools-snap-service/compare/v3.2.2...v3.2.3) (2023-06-19)

### Chores

* **security:** update Chromium/puppeteer


## [3.2.2](https://github.com/UN-OCHA/tools-snap-service/compare/v3.2.1...v3.2.2) (2023-05-08)

### Chores

* **security:** update Chromium/puppeteer


## [3.2.1](https://github.com/UN-OCHA/tools-snap-service/compare/v3.2.0...v3.2.1) (2023-03-27)

### Bug Fixes

* **security:** update Chromium/puppeteer ([c759f90](https://github.com/UN-OCHA/tools-snap-service/commit/c759f901d590818166639e4f4aa678a800e7515a))
* **ci:** only run tests during PRs


## [3.2.0](https://github.com/UN-OCHA/tools-snap-service/compare/v3.1.1...v3.2.0) (2023-02-13)

### Features

* Humanitarian Action logo ([4e1573e](https://github.com/UN-OCHA/tools-snap-service/commit/4e1573efc0f74fea85dd0c5cec103e260d7ddfcc))

### Bug Fixes

* return explicit 400 for invalid URLs ([9dacf9a](https://github.com/UN-OCHA/tools-snap-service/commit/9dacf9ad99c81ed137266d638414f31a39a656f3))
* return HTTP 400 when URL isn't reachable ([4c30fe5](https://github.com/UN-OCHA/tools-snap-service/commit/4c30fe5141bae31a4e06542509f68d97971db4a5))
* **security:** update Chromium/puppeteer ([920228a](https://github.com/UN-OCHA/tools-snap-service/commit/920228a9d429e6d3d5c12146c125413b46194b73))


## [3.1.1](https://github.com/UN-OCHA/tools-snap-service/compare/v3.1.0...v3.1.1) (2023-01-09)

### Bug Fixes

* **security:** update Chromium/puppeteer ([4bfc7b7](https://github.com/UN-OCHA/tools-snap-service/commit/4bfc7b727adff15608457b80d21d3089addc4ba6))
* **security:** regular dependency updates


## [3.1.0](https://github.com/UN-OCHA/tools-snap-service/compare/v3.0.4...v3.1.0) (2022-11-21)

### Features

* Elastic APM support. ([e479a11](https://github.com/UN-OCHA/tools-snap-service/commit/e479a111759e81aab473fec09a9fbb3790eab026))

### Bug Fixes

* **security:** update Chromium/puppeteer ([542b1b8](https://github.com/UN-OCHA/tools-snap-service/commit/542b1b8e3185ebd3cd6b9fff24dc048bc900adb6))


## [3.0.4](https://github.com/UN-OCHA/tools-snap-service/compare/v3.0.3...v3.0.4) (2022-10-10)

### Bug Fixes

* all boolean params accept case-insensitive strings ([d623b14](https://github.com/UN-OCHA/tools-snap-service/commit/d623b1405ee8116d10da6f746954fa8d6e76903a))
* remove deprecated page.waitFor function calls ([30fcae7](https://github.com/UN-OCHA/tools-snap-service/commit/30fcae7246fc305d5ec71fb00443fcafa22aeb88))
* **security:** update Chromium/puppeteer ([a06d07e](https://github.com/UN-OCHA/tools-snap-service/commit/a06d07e4e065068315dc0c23f893a56e1f804b89))


## [3.0.3](https://github.com/UN-OCHA/tools-snap-service/compare/v3.0.2...v3.0.3) (2022-07-18)

### Bug Fixes

* **security:** update Chromium/puppeteer ([2f2ac76](https://github.com/UN-OCHA/tools-snap-service/commit/2f2ac768cc4f1d3e878f87648d1cfd7d886e183a))


## [3.0.2](https://github.com/UN-OCHA/tools-snap-service/compare/v3.0.0...v3.0.2) (2022-06-06)

### Bug Fixes

* **security:** update Chromium/puppeteer ([9fc6d29](https://github.com/UN-OCHA/tools-snap-service/commit/9fc6d29fc1535025aa01bf40e2efc1dfe9049cf3))
* upgrade puppteer to match latest Chromium stable ([e48163b](https://github.com/UN-OCHA/tools-snap-service/commit/e48163b8a53a68fdfc3dc975ad5b7ff833cd0a87))


## [3.0.1](https://github.com/UN-OCHA/tools-snap-service/compare/v3.0.0...v3.0.1) (2022-04-25)

### Bug Fixes

* upgrade puppteer to match latest Chromium stable ([e48163b](https://github.com/UN-OCHA/tools-snap-service/commit/e48163b8a53a68fdfc3dc975ad5b7ff833cd0a87))


## [3.0.0](https://github.com/UN-OCHA/tools-snap-service/compare/v2.8.2...v3.0.0) (2022-03-14)

### ⚠ BREAKING CHANGES

* return 400 instead of 422 for all validation errors ([b8fb1fc](https://github.com/UN-OCHA/tools-snap-service/commit/b8fb1fc6c515a10958b390093378e1bed5cc7b76))
* when hostname of `url` parameter isn't in our allow-list, return 403 ([c59b0ff](https://github.com/UN-OCHA/tools-snap-service/commit/c59b0ff96d80eec0169f9b5165b65708e53c8fb4))
* **status:** If everything is ok, we now send 200 with the number of concurrent requests, instead of the old HTTP 204. If we are at our limit for concurrent requests, we send HTTP 429. Refs: SNAP-80

### Features

* return HTTP 405 for any `GET` request to /snap ([fd0d29d](https://github.com/UN-OCHA/tools-snap-service/commit/fd0d29d94ba7c3d46383190378bb7c232ec2dd00))

### Bug Fixes

* upgrade puppteer to match latest Chromium stable ([369ea02](https://github.com/UN-OCHA/tools-snap-service/commit/369ea02b0a1c9600435b085b42588a290af5ce44))


## [2.8.2](https://github.com/UN-OCHA/tools-snap-service/compare/v2.8.1...v2.8.2) (2022-01-31)

- **security**: update ansi-regex ([3cbd72f](https://github.com/UN-OCHA/tools-snap-service/commit/3cbd72f35b308fb8cff9c63549ca18c1c535d208))
- **security**: update eslint ([e5b12d3](https://github.com/UN-OCHA/tools-snap-service/commit/e5b12d3fe12d68a208b7bbfc48be356f188d2fbb))
- **security**: update Chromium/puppeteer ([a68a469](https://github.com/UN-OCHA/tools-snap-service/commit/a68a4690134a94531dda0bf2def4e8b293070dba))

### [2.8.1](https://github.com/UN-OCHA/tools-snap-service/compare/v2.8.0...v2.8.1) (2022-01-20)


### Bug Fixes

* adjust GMS SVG ([1e4ac94](https://github.com/UN-OCHA/tools-snap-service/commit/1e4ac9431fa1bffe17794e630574fc8d906e8bb3))

## [2.8.0](https://github.com/UN-OCHA/tools-snap-service/compare/v2.3.5...v2.8.0) (2021-11-08)


### Features

* adopt standard-version to automate CHANGELOG generation ([8b05f86](https://github.com/UN-OCHA/tools-snap-service/commit/8b05f8605b0262f7dfd019a84258c11542412fba))
