# Changelog

## [7.1.0](https://github.com/prefapp/features/compare/build_and_dispatch_docker_images-v7.0.0...build_and_dispatch_docker_images-v7.1.0) (2026-12-14)


### Features

* **features_repo:** add `yaml-safe-ref` and `build-images-vars` formats ([#1488](https://github.com/prefapp/features/issues/1488)) ([aa5e823](https://github.com/prefapp/features/commit/aa5e823211245108ab7f1d2805beb1053742e0fa))

## [7.0.0](https://github.com/prefapp/features/compare/build_and_dispatch_docker_images-v6.1.0...build_and_dispatch_docker_images-v7.0.0) (2026-11-20)


### ⚠ BREAKING CHANGES

* **`build_and_dispatch_docker_images`:** prepare workflows for new build_images version ([#1431](https://github.com/prefapp/features/issues/1431))

### Features

* **`build_and_dispatch_docker_images`:** prepare workflows for new build_images version ([#1431](https://github.com/prefapp/features/issues/1431)) ([cf4c3dc](https://github.com/prefapp/features/commit/cf4c3dcefceeb27875d7a8c5e2acc1bf9981b467))


### Bug Fixes

* Updated feature tests to use claims instead of CRs ([#1363](https://github.com/prefapp/features/issues/1363)) ([e0654a8](https://github.com/prefapp/features/commit/e0654a82aae3d3807ce04696fe228ca9c7bd0bb1))

## [6.1.0](https://github.com/prefapp/features/compare/build_and_dispatch_docker_images-v6.0.0...build_and_dispatch_docker_images-v6.1.0) (2026-11-05)


### Features

* Declare labels with patching functionality ([#1233](https://github.com/prefapp/features/issues/1233)) ([ee4227f](https://github.com/prefapp/features/commit/ee4227fcef821c3b96d9a16cf40404b3ceef98c3))

## [6.0.0](https://github.com/prefapp/features/compare/build_and_dispatch_docker_images-v5.7.2...build_and_dispatch_docker_images-v6.0.0) (2026-10-05)


### ⚠ BREAKING CHANGES

* Add format to all existing features ([#1249](https://github.com/prefapp/features/issues/1249))

### Features

* Add format to all existing features ([#1249](https://github.com/prefapp/features/issues/1249)) ([bccb398](https://github.com/prefapp/features/commit/bccb3981b1ac32e0552e9c9bfdd1cd1cf8cec491))

## [5.7.2](https://github.com/prefapp/features/compare/build_and_dispatch_docker_images-v5.7.1...build_and_dispatch_docker_images-v5.7.2) (2026-10-01)


### Bug Fixes

* pin version for ACTION_RUN_DAGGER in config.yaml ([#1345](https://github.com/prefapp/features/issues/1345)) ([5f8bb9a](https://github.com/prefapp/features/commit/5f8bb9a51d99c961596e7023edde661eae1a8d14))

## [5.7.1](https://github.com/prefapp/features/compare/build_and_dispatch_docker_images-v5.7.0...build_and_dispatch_docker_images-v5.7.1) (2026-10-01)


### Bug Fixes

* specify GitHub token permissions ([b1cf709](https://github.com/prefapp/features/commit/b1cf7095eca7a648905c4c22d122766cbc993fd2))

## [5.7.0](https://github.com/prefapp/features/compare/build_and_dispatch_docker_images-v5.6.1...build_and_dispatch_docker_images-v5.7.0) (2026-10-01)


### Features

* **schema:** add top-level description to all features ([#1281](https://github.com/prefapp/features/issues/1281)) ([b3df3de](https://github.com/prefapp/features/commit/b3df3de88f4f27320a9152d7d7728d9dbebec6d1))


### Bug Fixes

* `build_and_dispatch_docker_images` readiness ([#1341](https://github.com/prefapp/features/issues/1341)) ([b83643f](https://github.com/prefapp/features/commit/b83643f397d45326e0d565da4ea472dcad8a4c8b))
* README for build and dispatch workflows ([#1263](https://github.com/prefapp/features/issues/1263)) ([f510612](https://github.com/prefapp/features/commit/f51061280fbd352757430022b5a3d7a0c8eb623a))

## [5.6.1](https://github.com/prefapp/features/compare/build_and_dispatch_docker_images-v5.6.0...build_and_dispatch_docker_images-v5.6.1) (2026-08-10)


### Bug Fixes

* Default value for `prereleases_dereference_enabled` ([#1220](https://github.com/prefapp/features/issues/1220)) ([3a55aa7](https://github.com/prefapp/features/commit/3a55aa7073f8ffeaf92333fa839de3a163ae8fbf))

## [5.6.0](https://github.com/prefapp/features/compare/build_and_dispatch_docker_images-v5.5.0...build_and_dispatch_docker_images-v5.6.0) (2026-08-10)


### Features

* Add new dereference_enabled checkbox for build workflows ([#1207](https://github.com/prefapp/features/issues/1207)) ([3a30536](https://github.com/prefapp/features/commit/3a30536048d7d6c6c3f188bc89c18dee5ba13dcc))

## [5.5.0](https://github.com/prefapp/features/compare/build_and_dispatch_docker_images-v5.4.3...build_and_dispatch_docker_images-v5.5.0) (2026-07-22)


### Features

* add json-schema per feature ([#1131](https://github.com/prefapp/features/issues/1131)) ([2c3e1c9](https://github.com/prefapp/features/commit/2c3e1c9bbfc402c170448581e52a326e744270f0))

## [5.4.3](https://github.com/prefapp/features/compare/build_and_dispatch_docker_images-v5.4.2...build_and_dispatch_docker_images-v5.4.3) (2026-07-03)


### Bug Fixes

* `trigger_deployment` improvements ([#1091](https://github.com/prefapp/features/issues/1091)) ([d04bd28](https://github.com/prefapp/features/commit/d04bd28d6215d59d13d9fc8135b6c1ba2a55bb30))

## [5.4.2](https://github.com/prefapp/features/compare/build_and_dispatch_docker_images-v5.4.1...build_and_dispatch_docker_images-v5.4.2) (2026-06-03)


### Bug Fixes

* `build_dockers_images` error on merge summaries ([#1071](https://github.com/prefapp/features/issues/1071)) ([1b3d38c](https://github.com/prefapp/features/commit/1b3d38cf23f485596852adbbf2dcb42ba232556e))
* attend code review comments ([#1077](https://github.com/prefapp/features/issues/1077)) ([0ff7f94](https://github.com/prefapp/features/commit/0ff7f948a9cee27b32a82798a0e379c9c4ab366c))

## [5.4.1](https://github.com/prefapp/features/compare/build_and_dispatch_docker_images-v5.4.0...build_and_dispatch_docker_images-v5.4.1) (2026-06-02)


### Bug Fixes

* `build_dockers_images` error on merge summaries ([#1067](https://github.com/prefapp/features/issues/1067)) ([417add9](https://github.com/prefapp/features/commit/417add9dd26ecca6d55b1ea8cdf4b89b09e5c84d))

## [5.4.0](https://github.com/prefapp/features/compare/build_and_dispatch_docker_images-v5.3.6...build_and_dispatch_docker_images-v5.4.0) (2026-06-01)


### Features

* **build_and_dispatch_docker_images:** added new vars and update actions ([#1031](https://github.com/prefapp/features/issues/1031)) ([38340a7](https://github.com/prefapp/features/commit/38340a77e52f0e6b584812db0694d4eb2b67059e))

## [5.3.6](https://github.com/prefapp/features/compare/build_and_dispatch_docker_images-v5.3.5...build_and_dispatch_docker_images-v5.3.6) (2026-04-30)


### Bug Fixes

* Add support for secrets in `build_docker_*` workflows ([#914](https://github.com/prefapp/features/issues/914)) ([e1cbaec](https://github.com/prefapp/features/commit/e1cbaec55499b92c7f6cb6ba08cf1c2fb9ecb2ac))

## [5.3.5](https://github.com/prefapp/features/compare/build_and_dispatch_docker_images-v5.3.4...build_and_dispatch_docker_images-v5.3.5) (2026-04-14)


### Bug Fixes

* **build_and_dispatch_docker_images:** manual build snapshot autodeploy fix grep values ([#952](https://github.com/prefapp/features/issues/952)) ([806fd4b](https://github.com/prefapp/features/commit/806fd4b1b761cb895cac879645f11521ebe4c11b))

## [5.3.4](https://github.com/prefapp/features/compare/build_and_dispatch_docker_images-v5.3.3...build_and_dispatch_docker_images-v5.3.4) (2026-04-14)


### Bug Fixes

* **build_and_dispatch_docker_images:** retrieve original commit for manual snapshot builds in auto-deploy ([#947](https://github.com/prefapp/features/issues/947)) ([f0bc406](https://github.com/prefapp/features/commit/f0bc4061be2bf4d025158d72a7f07131aab4a3dd))

## [5.3.3](https://github.com/prefapp/features/compare/build_and_dispatch_docker_images-v5.3.2...build_and_dispatch_docker_images-v5.3.3) (2026-04-13)


### Bug Fixes

* **build_and_dispatch_docker_images:** add autodeploy option in manual build snapshot ([#944](https://github.com/prefapp/features/issues/944)) ([9434f5b](https://github.com/prefapp/features/commit/9434f5bc04d6cc34db573e5282a9c69a113f6d2d))

## [5.3.2](https://github.com/prefapp/features/compare/build_and_dispatch_docker_images-v5.3.1...build_and_dispatch_docker_images-v5.3.2) (2026-04-08)


### Bug Fixes

* **build_and_dispatch_docker_images:** support of filter paths and push events ([#933](https://github.com/prefapp/features/issues/933)) ([e530eb0](https://github.com/prefapp/features/commit/e530eb0db22fa906fb6c4b3aca9ada4d3fa9d677))
* revert unintended change ([7b69504](https://github.com/prefapp/features/commit/7b695044a46fb304702d2016085695d49e25595e))

## [5.3.1](https://github.com/prefapp/features/compare/build_and_dispatch_docker_images-v5.3.0...build_and_dispatch_docker_images-v5.3.1) (2026-03-20)


### Bug Fixes

* minor corrections ([#907](https://github.com/prefapp/features/issues/907)) ([3e004c9](https://github.com/prefapp/features/commit/3e004c98138e1d1aa15decd96efe33fa75ee9787))

## [5.3.0](https://github.com/prefapp/features/compare/build_and_dispatch_docker_images-v5.2.0...build_and_dispatch_docker_images-v5.3.0) (2026-03-18)


### Features

* Allow multiple images per job ([#904](https://github.com/prefapp/features/issues/904)) ([5525c8e](https://github.com/prefapp/features/commit/5525c8ec31b7f0323f0c8be589d29e6d24c79e50))

## [5.2.0](https://github.com/prefapp/features/compare/build_and_dispatch_docker_images-v5.1.4...build_and_dispatch_docker_images-v5.2.0) (2026-03-11)


### Features

* new build_and_dispatch use case ([#825](https://github.com/prefapp/features/issues/825)) ([6a247ce](https://github.com/prefapp/features/commit/6a247ce2942e22cde7859070cf97ab1ca2a6ae1f))


### Bug Fixes

* **build_and_dispatch_docker_images:** support config trigger filter env ([#889](https://github.com/prefapp/features/issues/889)) ([daada24](https://github.com/prefapp/features/commit/daada24e220ade888083d342bec7c669dc93a397))
* Fixes suggested by copilot ([#830](https://github.com/prefapp/features/issues/830)) ([66ace19](https://github.com/prefapp/features/commit/66ace19e84e39cd8a11799e234c43c4e614d848c))
* Remove incorrect token usage ([#895](https://github.com/prefapp/features/issues/895)) ([1daa44f](https://github.com/prefapp/features/commit/1daa44fc78f51b888c8c624893315b087db82646))

## [5.1.4](https://github.com/prefapp/features/compare/build_and_dispatch_docker_images-v5.1.3...build_and_dispatch_docker_images-v5.1.4) (2026-02-09)


### Bug Fixes

* Simplify UX ([#820](https://github.com/prefapp/features/issues/820)) ([abe10d1](https://github.com/prefapp/features/commit/abe10d1d80c5d145ec6613c8f4c50fa659af3205))
* Updated build_images docs to include new fields ([#807](https://github.com/prefapp/features/issues/807)) ([835b2db](https://github.com/prefapp/features/commit/835b2db4ffa20b713282f53c5db260771d36f44d))

## [5.1.3](https://github.com/prefapp/features/compare/build_and_dispatch_docker_images-v5.1.2...build_and_dispatch_docker_images-v5.1.3) (2025-10-30)


### Bug Fixes

* Add default value to .firestartr arg ([#735](https://github.com/prefapp/features/issues/735)) ([aed0204](https://github.com/prefapp/features/commit/aed02048d3a5755aa375d4d11387d2c396db06c3))
* Document features args ([#737](https://github.com/prefapp/features/issues/737)) ([5bdd3c5](https://github.com/prefapp/features/commit/5bdd3c51937d745c57909ae6797918b39d70e2e8))

## [5.1.2](https://github.com/prefapp/features/compare/build_and_dispatch_docker_images-v5.1.1...build_and_dispatch_docker_images-v5.1.2) (2025-10-20)


### Bug Fixes

* Show user input on make_dispatches.yaml workflow ([#726](https://github.com/prefapp/features/issues/726)) ([1292f64](https://github.com/prefapp/features/commit/1292f64b00e49da75b0cebf8967581400bee746e))

## [5.1.1](https://github.com/prefapp/features/compare/build_and_dispatch_docker_images-v5.1.0...build_and_dispatch_docker_images-v5.1.1) (2025-07-16)


### Bug Fixes

* Updated build_and_dispatch_docker_images' readme file ([#596](https://github.com/prefapp/features/issues/596)) ([9eadec1](https://github.com/prefapp/features/commit/9eadec17f25d73a0325a2cae93c313e4b2d5b8ae))

## [5.1.0](https://github.com/prefapp/features/compare/build_and_dispatch_docker_images-v5.0.7...build_and_dispatch_docker_images-v5.1.0) (2025-07-03)


### Features

* [build_and_dispatch_docker_images] Use specific github app and feature maintaineance ([#586](https://github.com/prefapp/features/issues/586)) ([abe5370](https://github.com/prefapp/features/commit/abe53703b7b3d3a1ffe92fabef05c738efaa83d0))


### Bug Fixes

* install latest features_renderer ([#582](https://github.com/prefapp/features/issues/582)) ([7944e51](https://github.com/prefapp/features/commit/7944e51e95d96dd03783a5be96e5ffeea2b5763f))

## [5.0.7](https://github.com/prefapp/features/compare/build_and_dispatch_docker_images-v5.0.6...build_and_dispatch_docker_images-v5.0.7) (2025-06-19)


### Bug Fixes

* Removed folder creation when checking out the caller repo in make_dispatches workflow ([#571](https://github.com/prefapp/features/issues/571)) ([1e1290e](https://github.com/prefapp/features/commit/1e1290ed6f74fc7f8df8e21438f42de668775fec))

## [5.0.6](https://github.com/prefapp/features/compare/build_and_dispatch_docker_images-v5.0.5...build_and_dispatch_docker_images-v5.0.6) (2025-06-17)


### Bug Fixes

* Added missing build_and_dispatch_docker_images test ([#473](https://github.com/prefapp/features/issues/473)) ([3535bd5](https://github.com/prefapp/features/commit/3535bd5df3de44466aef3a38af3badd0cc17e0c4))
* Trigger snapshots workflow ([#567](https://github.com/prefapp/features/issues/567)) ([861b423](https://github.com/prefapp/features/commit/861b423fa740e8a1683ef8692666f9d51e54b1bc))

## [5.0.5](https://github.com/prefapp/features/compare/build_and_dispatch_docker_images-v5.0.4...build_and_dispatch_docker_images-v5.0.5) (2025-06-07)


### Bug Fixes

* permissions ([#541](https://github.com/prefapp/features/issues/541)) ([146e715](https://github.com/prefapp/features/commit/146e715b62ae650711b28d0c8f514d505eef0de8))

## [5.0.4](https://github.com/prefapp/features/compare/build_and_dispatch_docker_images-v5.0.3...build_and_dispatch_docker_images-v5.0.4) (2025-05-30)


### Bug Fixes

* Fixed config file pointing to non existent file ([#513](https://github.com/prefapp/features/issues/513)) ([e4aa36b](https://github.com/prefapp/features/commit/e4aa36bc2a4a6d60eece69c36d5bf1806a548a18))

## [5.0.3](https://github.com/prefapp/features/compare/build_and_dispatch_docker_images-v5.0.2...build_and_dispatch_docker_images-v5.0.3) (2025-05-28)


### Bug Fixes

* Fixed tests in all modules ([#472](https://github.com/prefapp/features/issues/472)) ([c77267b](https://github.com/prefapp/features/commit/c77267b227ef5ebc4adf4f74fc26da3b5b96e226))
* YAMLLint config ([#511](https://github.com/prefapp/features/issues/511)) ([c064e46](https://github.com/prefapp/features/commit/c064e46d409a26f7d56c17486bd5d1e7dbc8be1d))

## [5.0.2](https://github.com/prefapp/features/compare/build_and_dispatch_docker_images-v5.0.1...build_and_dispatch_docker_images-v5.0.2) (2025-04-30)


### Bug Fixes

* Improved clarity of build_and_dispatch_docker_images docs ([#447](https://github.com/prefapp/features/issues/447)) ([8d3bbb2](https://github.com/prefapp/features/commit/8d3bbb2f76e1d38485b6b89b64de589fa8727b58))

## [5.0.1](https://github.com/prefapp/features/compare/build_and_dispatch_docker_images-v5.0.0...build_and_dispatch_docker_images-v5.0.1) (2025-03-25)


### Bug Fixes

* Added lit constants to build_and_dispatch_docker_images feature ([c42605d](https://github.com/prefapp/features/commit/c42605d03db94fa5ad6273c56cc48d7a0ac416a2))
* Renamed UBUNTU_VERSION to RUNNER_VERSION ([167806a](https://github.com/prefapp/features/commit/167806a7a3173026ca10b41f59e73a2b0d8e144c))
* Replace constants with lit ([3f31d38](https://github.com/prefapp/features/commit/3f31d38e31873abfe4eaf1c44ade6c7e4552aa4b))

## [5.0.0](https://github.com/prefapp/features/compare/build_and_dispatch_docker_images-v4.0.5...build_and_dispatch_docker_images-v5.0.0) (2025-03-05)


### ⚠ BREAKING CHANGES

* Update make_dispatches.yaml ([#379](https://github.com/prefapp/features/issues/379))

### Features

* Update make_dispatches.yaml ([#379](https://github.com/prefapp/features/issues/379)) ([ad542fc](https://github.com/prefapp/features/commit/ad542fc9425b5eeea928072406ab068c75aa4aa8))

## [4.0.5](https://github.com/prefapp/features/compare/build_and_dispatch_docker_images-v4.0.4...build_and_dispatch_docker_images-v4.0.5) (2025-02-20)


### Bug Fixes

* Fixed build_and_dispatch_docker_images workflow inputs documentation ([fd03f6a](https://github.com/prefapp/features/commit/fd03f6ab6f725627537225e0f0175535ca2da369))
* Improved build_and_dispatch_docker_images documentation ([1219e6d](https://github.com/prefapp/features/commit/1219e6dc7598cbeebd5ec900dc46b54a6ca856f4))
* Update build_and_dispatch_docker_image docs for make_dispatches v3 ([27b56d0](https://github.com/prefapp/features/commit/27b56d036148323e4677f7ca38be952ff44cdc39))

## [4.0.4](https://github.com/prefapp/features/compare/build_and_dispatch_docker_images-v4.0.3...build_and_dispatch_docker_images-v4.0.4) (2025-01-27)


### Bug Fixes

* build_and_dispatch workflows ([#334](https://github.com/prefapp/features/issues/334)) ([83f1fed](https://github.com/prefapp/features/commit/83f1fed9fd489cde9eaadb33664adb4c3404b060))

## [4.0.3](https://github.com/prefapp/features/compare/build_and_dispatch_docker_images-v4.0.2...build_and_dispatch_docker_images-v4.0.3) (2025-01-23)


### Bug Fixes

* Merge pull request [#332](https://github.com/prefapp/features/issues/332) from prefapp/fix/release ([a46907d](https://github.com/prefapp/features/commit/a46907dbdd2670e1fc16499102a2a5dee428242a))
* release ([a46907d](https://github.com/prefapp/features/commit/a46907dbdd2670e1fc16499102a2a5dee428242a))
* release ([7d2fe55](https://github.com/prefapp/features/commit/7d2fe55babf4b1d87d417e0a9382615d2d8c590f))

## [4.0.2](https://github.com/prefapp/features/compare/build_and_dispatch_docker_images-v4.0.1...build_and_dispatch_docker_images-v4.0.2) (2025-01-23)


### Bug Fixes

* Merge pull request [#328](https://github.com/prefapp/features/issues/328) from prefapp/test/test-commit ([6bf4362](https://github.com/prefapp/features/commit/6bf436211d1ff7f9af62cebf4d77a49f0bd4918f))
* Update make_dispatches.yaml ([6bf4362](https://github.com/prefapp/features/commit/6bf436211d1ff7f9af62cebf4d77a49f0bd4918f))
* Update make_dispatches.yaml ([4ed0174](https://github.com/prefapp/features/commit/4ed017469b7035267c0ab56e1fcb63f007941883))

## [4.0.1](https://github.com/prefapp/features/compare/build_and_dispatch_docker_images-v4.0.0...build_and_dispatch_docker_images-v4.0.1) (2025-01-23)


### Bug Fixes

* Parameter quoting on make_dispatches workflow file ([8ba2f3e](https://github.com/prefapp/features/commit/8ba2f3e005f8ddc035845f31a7098a79861f42e2))

## [4.0.0](https://github.com/prefapp/features/compare/build_and_dispatch_docker_images-v3.0.0...build_and_dispatch_docker_images-v4.0.0) (2025-01-23)


### ⚠ BREAKING CHANGES

* Merge pull request #324 from prefapp/feat/release-new-build-and-dispatch-docker-image-version
* Updated build-and-dispatch-docker-images make_dispatches workflow to latest version
* Merge pull request #322 from prefapp/feat/update-build-and-dispatch-docker-images-version
* Updated build-and-dispatch-docker-images make_dispatches workflow to latest version

### Features

* Added new cluster parameters ([73f1f82](https://github.com/prefapp/features/commit/73f1f8272ef753476330e68f171dd1c4887df9a8))
* Merge pull request [#322](https://github.com/prefapp/features/issues/322) from prefapp/feat/update-build-and-dispatch-docker-images-version ([c0b370e](https://github.com/prefapp/features/commit/c0b370eb5a1c0b9e80f3e98fb149967e74797409))
* Updated build-and-dispatch-docker-images make_dispatches workflow to latest version ([c0b370e](https://github.com/prefapp/features/commit/c0b370eb5a1c0b9e80f3e98fb149967e74797409))
* Updated build-and-dispatch-docker-images make_dispatches workflow to latest version ([ae4830f](https://github.com/prefapp/features/commit/ae4830f077efb2392ce2ef1a6f7994f27990c507))
* Updated make_dispatches workflow to use app authentication instead of a PAT ([e4149eb](https://github.com/prefapp/features/commit/e4149eb52b17fe316d8d07378f46ea8b53004540))


### Bug Fixes

* Fixed filter_by_platform parameter name and description ([690d729](https://github.com/prefapp/features/commit/690d7298c734d6bda1bd199f465ae1c0a11678d2))
* Merge pull request [#324](https://github.com/prefapp/features/issues/324) from prefapp/feat/release-new-build-and-dispatch-docker-image-version ([aff72c8](https://github.com/prefapp/features/commit/aff72c8d118c4f49a42c4486b441a0c7a9029493))
* Removed 11th workflow input parameter ([d4ab3ef](https://github.com/prefapp/features/commit/d4ab3eff540de941a3c260036a6b8f40c511fb72))
* Removed unused parameter ([3914feb](https://github.com/prefapp/features/commit/3914febaee63e9ac6b0f8731a87f08cc3911bb36))
* Small change to release new version ([aff72c8](https://github.com/prefapp/features/commit/aff72c8d118c4f49a42c4486b441a0c7a9029493))
* Small change to release new version ([924b323](https://github.com/prefapp/features/commit/924b323de0231375982a98fd57b67cc1d6fe8cd5))
* Small update to workflow parameters description ([be3dcab](https://github.com/prefapp/features/commit/be3dcab129b2f64f01e987696e396c939d48459a))

## [3.0.0](https://github.com/prefapp/features/compare/build_and_dispatch_docker_images-v2.0.1...build_and_dispatch_docker_images-v3.0.0) (2024-10-29)


### ⚠ BREAKING CHANGES

* Updated make_dispatches.yaml workflow to v2
* Merge pull request #314 from prefapp/feat/update-make-dispatches-version
* Updated make_dispatches.yaml workflow to v2

### Features

* Merge pull request [#314](https://github.com/prefapp/features/issues/314) from prefapp/feat/update-make-dispatches-version ([ba5ab8f](https://github.com/prefapp/features/commit/ba5ab8ff3fd7e6523d27ced2c121f7ea087027a5))
* Updated make_dispatches.yaml workflow to v2 ([ba5ab8f](https://github.com/prefapp/features/commit/ba5ab8ff3fd7e6523d27ced2c121f7ea087027a5))
* Updated make_dispatches.yaml workflow to v2 ([6e4c1c1](https://github.com/prefapp/features/commit/6e4c1c1b4e2844ffb6c0d3ab4152f88135b7e3b6))

## [2.0.1](https://github.com/prefapp/features/compare/build_and_dispatch_docker_images-v2.0.0...build_and_dispatch_docker_images-v2.0.1) (2024-10-11)


### Bug Fixes

* pass secrets explicity ([#308](https://github.com/prefapp/features/issues/308)) ([e8e3d89](https://github.com/prefapp/features/commit/e8e3d89cbbd545fdb7ed98937c21b88c87dd44a8))

## [2.0.0](https://github.com/prefapp/features/compare/build_and_dispatch_docker_images-v1.1.0...build_and_dispatch_docker_images-v2.0.0) (2024-10-07)


### ⚠ BREAKING CHANGES

* update build_and_dispatch_docker_images ([#296](https://github.com/prefapp/features/issues/296))

### Features

* update build_and_dispatch_docker_images ([#296](https://github.com/prefapp/features/issues/296)) ([9073a26](https://github.com/prefapp/features/commit/9073a264287cd2398307f1d916220332f5c807c3))

## [1.1.0](https://github.com/prefapp/features/compare/build_and_dispatch_docker_images-v1.0.0...build_and_dispatch_docker_images-v1.1.0) (2024-09-27)


### Features

* Added config verification workflow for this feature ([e3aa776](https://github.com/prefapp/features/commit/e3aa7763bd2f152cdfb1561ac8a4e7c2c2269e68))
* Added support for verifying old extension YAMLs ([1694244](https://github.com/prefapp/features/commit/169424423758dc7cd4905e68e12917fea06c8777))
* Merge pull request [#287](https://github.com/prefapp/features/issues/287) from prefapp/feat/verify-features-config ([e3aa776](https://github.com/prefapp/features/commit/e3aa7763bd2f152cdfb1561ac8a4e7c2c2269e68))
* Updated workflow to use dorny/paths-filter to check if the config files have been changed ([0dd2bec](https://github.com/prefapp/features/commit/0dd2bec2ef8cf5c75cb34fcb4cc1680f23f64a95))


### Bug Fixes

* Added missing parameter to dorny/paths-filter ([fd0c4d1](https://github.com/prefapp/features/commit/fd0c4d101af1dd67c41325646fa3343b8ffe4752))
* Removed depth: 0 from actions/checkout ([1696da0](https://github.com/prefapp/features/commit/1696da00cff23fbee39cd07f8893d6b0e7b1885c))
* Simplified workflow ([1efb417](https://github.com/prefapp/features/commit/1efb41737e360806d28369163173d484d797c0b9))

## [1.0.0](https://github.com/prefapp/features/compare/build_and_dispatch_docker_images-v0.7.0...build_and_dispatch_docker_images-v1.0.0) (2024-09-18)


### ⚠ BREAKING CHANGES

* add permission `packages:write` and remove unused step ([#283](https://github.com/prefapp/features/issues/283))

### Features

* add permission `packages:write` and remove unused step ([#283](https://github.com/prefapp/features/issues/283)) ([79c32d0](https://github.com/prefapp/features/commit/79c32d0a6060f7a3e856a2fbefcda11fff1f321e))


### Bug Fixes

* overwrite_version workflow documentation ([bdf43e7](https://github.com/prefapp/features/commit/bdf43e72e0d5068d22771d56ee1da438b4e5d88a))
* Updated actual feature documentation ([355d1e5](https://github.com/prefapp/features/commit/355d1e5f8230a8b4e286b36fc269d5e2cf87c0c3))

## [0.7.0](https://github.com/prefapp/features/compare/build_and_dispatch_docker_images-v0.6.1...build_and_dispatch_docker_images-v0.7.0) (2024-08-23)


### Features

* Added new flavor filter argument ([7f09016](https://github.com/prefapp/features/commit/7f090169b686689a88871aabb674e5f462fe5f8a))
* Added new flavor filter argument ([c953673](https://github.com/prefapp/features/commit/c95367341f4678401461130fcd01ab6bf3e7b4d1))
* Merge pull request [#279](https://github.com/prefapp/features/issues/279) from prefapp/feat/add-flavor-filter ([7f09016](https://github.com/prefapp/features/commit/7f090169b686689a88871aabb674e5f462fe5f8a))

## [0.6.1](https://github.com/prefapp/features/compare/build_and_dispatch_docker_images-v0.6.0...build_and_dispatch_docker_images-v0.6.1) (2024-08-21)


### Bug Fixes

* Merge pull request [#275](https://github.com/prefapp/features/issues/275) from prefapp/fix/remove-emojis-from-workflows ([d196d19](https://github.com/prefapp/features/commit/d196d19b772404f2317c0f544f73fecdb63e0c90))
* Removed emojis from make_dispatches.yaml as they are not properly base64 encoded ([d196d19](https://github.com/prefapp/features/commit/d196d19b772404f2317c0f544f73fecdb63e0c90))
* Removed emojis from make_dispatches.yaml as they are not properly base64 encoded ([75f9000](https://github.com/prefapp/features/commit/75f9000982a84e3313f237fb75b5ba13a5b31d2a))

## [0.6.0](https://github.com/prefapp/features/compare/build_and_dispatch_docker_images-v0.5.0...build_and_dispatch_docker_images-v0.6.0) (2024-08-21)


### Features

* Merge pull request [#273](https://github.com/prefapp/features/issues/273) from prefapp/feat/update-make-dispatches-workflow ([e18f572](https://github.com/prefapp/features/commit/e18f572da223f2cf18c36707e99191c80cf11efc))
* Updated make_dispatches.yaml to latest version ([e18f572](https://github.com/prefapp/features/commit/e18f572da223f2cf18c36707e99191c80cf11efc))
* Updated make_dispatches.yaml to latest version ([7c630e0](https://github.com/prefapp/features/commit/7c630e0048d680297eb1f1617398c699f3d03fb1))

## [0.5.0](https://github.com/prefapp/features/compare/build_and_dispatch_docker_images-v0.4.0...build_and_dispatch_docker_images-v0.5.0) (2024-08-14)


### Features

* support dynamic default branch interpolation ([#271](https://github.com/prefapp/features/issues/271)) ([bd038e5](https://github.com/prefapp/features/commit/bd038e5a3f4a5ad51138e420ef45d6493fcb120a))

## [0.4.0](https://github.com/prefapp/features/compare/build_and_dispatch_docker_images-v0.3.1...build_and_dispatch_docker_images-v0.4.0) (2024-08-14)


### Features

* Merge pull request [#267](https://github.com/prefapp/features/issues/267) from prefapp/feat/rename-build-and-dispatch ([c9dba6b](https://github.com/prefapp/features/commit/c9dba6b996a6760643e5c41ba497203d2039ab2b))
* renamed build_and_dispatch feature to build_and_dispatch_docker_images ([4756f0a](https://github.com/prefapp/features/commit/4756f0a2b5548f98202ec2998ed69401eb0bc537))
* Renamed build_and_dispatch feature to build_and_dispatch_docker_images ([c9dba6b](https://github.com/prefapp/features/commit/c9dba6b996a6760643e5c41ba497203d2039ab2b))

## [0.3.1](https://github.com/prefapp/features/compare/build_and_dispatch-v0.3.0...build_and_dispatch-v0.3.1) (2024-07-29)


### Bug Fixes

* patches array to object ([#261](https://github.com/prefapp/features/issues/261)) ([e72fb2c](https://github.com/prefapp/features/commit/e72fb2c7787caaa305029bd85b2abcde57ef6282))

## [0.3.0](https://github.com/prefapp/features/compare/build_and_dispatch-v0.2.1...build_and_dispatch-v0.3.0) (2024-07-29)


### Features

* new build and dispatch ([#260](https://github.com/prefapp/features/issues/260)) ([532d333](https://github.com/prefapp/features/commit/532d333197de0cd9bbac7fd3673dbf36eeaff018))

## [0.2.1](https://github.com/prefapp/features/compare/build_and_dispatch-v0.2.0...build_and_dispatch-v0.2.1) (2024-02-08)


### Bug Fixes

* Bump features version ([8f398b9](https://github.com/prefapp/features/commit/8f398b959cfbfb1f24b48337b4b80ae95a90f3f5))
* Merge pull request [#229](https://github.com/prefapp/features/issues/229) from prefapp/juanjosevazquezgil-patch-3 ([8f398b9](https://github.com/prefapp/features/commit/8f398b959cfbfb1f24b48337b4b80ae95a90f3f5))

## [0.2.0](https://github.com/prefapp/features/compare/build_and_dispatch-v0.1.3...build_and_dispatch-v0.2.0) (2024-01-08)


### Features

* Merge pull request [#221](https://github.com/prefapp/features/issues/221) from prefapp/fix/build_and_dispatch-config-file ([c428f6c](https://github.com/prefapp/features/commit/c428f6c737f70d5b52574b040bf0955d2a7b4035))
* Update config.yaml ([c428f6c](https://github.com/prefapp/features/commit/c428f6c737f70d5b52574b040bf0955d2a7b4035))

## [0.1.3](https://github.com/prefapp/features/compare/build_and_dispatch-v0.1.2...build_and_dispatch-v0.1.3) (2023-10-24)


### Bug Fixes

* Added missing parameters to build_and_dispatch and fixed existing ones ([63d2562](https://github.com/prefapp/features/commit/63d25624f1dd7f04db79b95a54854357e9a9f5ba))
* Added missing parameters to build_and_dispatch and fixed existing ones ([0f92da8](https://github.com/prefapp/features/commit/0f92da884f7418c366d9fa45216ae228a75d67ff))
* Merge pull request [#209](https://github.com/prefapp/features/issues/209) from prefapp/fix/add-missing-parameters-to-build-and-dispatch ([63d2562](https://github.com/prefapp/features/commit/63d25624f1dd7f04db79b95a54854357e9a9f5ba))

## [0.1.2](https://github.com/prefapp/features/compare/build_and_dispatch-v0.1.1...build_and_dispatch-v0.1.2) (2023-10-24)


### Bug Fixes

* Merge pull request [#207](https://github.com/prefapp/features/issues/207) from prefapp/test/add-additional-arguments-to-build-and-dispatch ([da112de](https://github.com/prefapp/features/commit/da112def6eb9aaee67efa2a8a44bb10dc162ba98))
* Updated build_and_dispatch config file to do some testing ([da112de](https://github.com/prefapp/features/commit/da112def6eb9aaee67efa2a8a44bb10dc162ba98))
* Updated build_and_dispatch config file to do some testing ([1a2c768](https://github.com/prefapp/features/commit/1a2c768ad69cdfc8a846442723ed3b3ccc76c0a4))

## [0.1.1](https://github.com/prefapp/features/compare/build_and_dispatch-v0.1.0...build_and_dispatch-v0.1.1) (2023-10-24)


### Bug Fixes

* Fixed build_and_dispatch files location ([939f78e](https://github.com/prefapp/features/commit/939f78ea21d521b4f94dd3d2220d680c2cd09cf4))
* Fixed build_and_dispatch files location ([d1d1468](https://github.com/prefapp/features/commit/d1d14684c6a8277f80649c7d670110b890e4a79d))
* Merge pull request [#205](https://github.com/prefapp/features/issues/205) from prefapp/fix/build-and-dispatch-files ([939f78e](https://github.com/prefapp/features/commit/939f78ea21d521b4f94dd3d2220d680c2cd09cf4))

## [0.1.0](https://github.com/prefapp/features/compare/build_and_dispatch-v0.0.1...build_and_dispatch-v0.1.0) (2023-10-24)


### Features

* Add build_and_dispatch feature ([178e792](https://github.com/prefapp/features/commit/178e792ba0d69aa9ec5da1de1d80e5e8ca0d39df))
* Add build_and_dispatch feature ([b2bc03e](https://github.com/prefapp/features/commit/b2bc03ede1866ef492540b5246cc89ff0f428d72))
* Merge pull request [#202](https://github.com/prefapp/features/issues/202) from prefapp/build_and_dispatch ([178e792](https://github.com/prefapp/features/commit/178e792ba0d69aa9ec5da1de1d80e5e8ca0d39df))


### Bug Fixes

* Test errors ([4626d70](https://github.com/prefapp/features/commit/4626d700db6088501a0748a3bb9510e79a43eb94))
