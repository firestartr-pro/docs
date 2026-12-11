# Changelog

## [4.2.2](https://github.com/prefapp/features/compare/terraform-infra-v4.2.1...terraform-infra-v4.2.2) (2026-12-11)


### Bug Fixes

* **terraform-infra:** make sed scripts and root tests work on macOS ([#1504](https://github.com/prefapp/features/issues/1504)) ([fc753f8](https://github.com/prefapp/features/commit/fc753f87d9952d8b07515b28a300d1b641486b85))

## [4.2.1](https://github.com/prefapp/features/compare/terraform-infra-v4.2.0...terraform-infra-v4.2.1) (2026-11-10)


### Bug Fixes

* **terraform-infra:** use merge SHA for apply validation ([#1444](https://github.com/prefapp/features/issues/1444)) ([ef13873](https://github.com/prefapp/features/commit/ef138736e64286fe6e82fc135ee84594ec635f4e))
* Updated feature tests to use claims instead of CRs ([#1363](https://github.com/prefapp/features/issues/1363)) ([e0654a8](https://github.com/prefapp/features/commit/e0654a82aae3d3807ce04696fe228ca9c7bd0bb1))

## [4.2.0](https://github.com/prefapp/features/compare/terraform-infra-v4.1.0...terraform-infra-v4.2.0) (2026-11-05)


### Features

* Declare labels with patching functionality ([#1233](https://github.com/prefapp/features/issues/1233)) ([ee4227f](https://github.com/prefapp/features/commit/ee4227fcef821c3b96d9a16cf40404b3ceef98c3))

## [4.1.0](https://github.com/prefapp/features/compare/terraform-infra-v4.0.0...terraform-infra-v4.1.0) (2026-11-02)


### Features

* **terraform-infra:** mount GitHub Environment secrets ([#1334](https://github.com/prefapp/features/issues/1334)) ([fa2cca3](https://github.com/prefapp/features/commit/fa2cca32271704a6b12550db5b3f5317b08fe608))

## [4.0.0](https://github.com/prefapp/features/compare/terraform-infra-v3.1.2...terraform-infra-v4.0.0) (2026-10-05)


### ⚠ BREAKING CHANGES

* Add format to all existing features ([#1249](https://github.com/prefapp/features/issues/1249))

### Features

* Add format to all existing features ([#1249](https://github.com/prefapp/features/issues/1249)) ([bccb398](https://github.com/prefapp/features/commit/bccb3981b1ac32e0552e9c9bfdd1cd1cf8cec491))

## [3.1.2](https://github.com/prefapp/features/compare/terraform-infra-v3.1.1...terraform-infra-v3.1.2) (2026-08-31)


### Bug Fixes

* discover ref modules when had local modules ([#1276](https://github.com/prefapp/features/issues/1276)) ([928c6a3](https://github.com/prefapp/features/commit/928c6a3f6776f8b40be1e59b8193a3538cc643d1))

## [3.1.1](https://github.com/prefapp/features/compare/terraform-infra-v3.1.0...terraform-infra-v3.1.1) (2026-08-26)


### Bug Fixes

* add read TF_VAR from environment ([#1265](https://github.com/prefapp/features/issues/1265)) ([2728297](https://github.com/prefapp/features/commit/2728297b7643a24a0366ad4545bdd4617a7b82ed))

## [3.1.0](https://github.com/prefapp/features/compare/terraform-infra-v3.0.0...terraform-infra-v3.1.0) (2026-08-25)


### Features

* update ref-sync with modules skiping ([65bc050](https://github.com/prefapp/features/commit/65bc0500356d5e45b3fe78696c6f4f2f144bc217))

## [3.0.0](https://github.com/prefapp/features/compare/terraform-infra-v2.3.0...terraform-infra-v3.0.0) (2026-08-05)


### ⚠ BREAKING CHANGES

* **terraform-infra:** add copy workspaces and ref-sync ([#1170](https://github.com/prefapp/features/issues/1170))

### Features

* **terraform-infra:** add copy workspaces and ref-sync ([#1170](https://github.com/prefapp/features/issues/1170)) ([8cbd3d4](https://github.com/prefapp/features/commit/8cbd3d4d8e010a302687cc66c934a84d1e937ed1))

## [2.3.0](https://github.com/prefapp/features/compare/terraform-infra-v2.2.0...terraform-infra-v2.3.0) (2026-07-22)


### Features

* add json-schema per feature ([#1131](https://github.com/prefapp/features/issues/1131)) ([2c3e1c9](https://github.com/prefapp/features/commit/2c3e1c9bbfc402c170448581e52a326e744270f0))

## [2.2.0](https://github.com/prefapp/features/compare/terraform-infra-v2.1.0...terraform-infra-v2.2.0) (2026-07-02)


### Features

* **terraform-infra:** change terraform-plan-apply WF to detect changes based on conventional commits ([#1110](https://github.com/prefapp/features/issues/1110)) ([3cdc07c](https://github.com/prefapp/features/commit/3cdc07ceeeb40869114e0f3a5192d95fd1191551))

## [2.1.0](https://github.com/prefapp/features/compare/terraform-infra-v2.0.0...terraform-infra-v2.1.0) (2026-06-09)


### Features

* **terraform-infra:** convert vars TF_VAR intro environment vars ([#1087](https://github.com/prefapp/features/issues/1087)) ([d0cbaed](https://github.com/prefapp/features/commit/d0cbaed14593ecd9e42f0f5df3461cbad19247a1))

## [2.0.0](https://github.com/prefapp/features/compare/terraform-infra-v1.8.2...terraform-infra-v2.0.0) (2026-05-29)


### ⚠ BREAKING CHANGES

* Update all action dependencies to use node24. ([#1047](https://github.com/prefapp/features/issues/1047))

### Bug Fixes

* Update all action dependencies to use node24. ([#1047](https://github.com/prefapp/features/issues/1047)) ([cf5a62a](https://github.com/prefapp/features/commit/cf5a62a927743696cac9d5a7e4bf26b1a85881fa))

## [1.8.2](https://github.com/prefapp/features/compare/terraform-infra-v1.8.1...terraform-infra-v1.8.2) (2026-04-10)


### Bug Fixes

* destructive workflows naming ([#940](https://github.com/prefapp/features/issues/940)) ([c5008b8](https://github.com/prefapp/features/commit/c5008b862b54a69aae46b23b89c09cdf45f9c4f8))

## [1.8.1](https://github.com/prefapp/features/compare/terraform-infra-v1.8.0...terraform-infra-v1.8.1) (2026-04-10)


### Bug Fixes

* update documentation for terraform-infra module ([#937](https://github.com/prefapp/features/issues/937)) ([e6cbd19](https://github.com/prefapp/features/commit/e6cbd19bf0083ef50accc40a60e4111ed9516da7))

## [1.8.0](https://github.com/prefapp/features/compare/terraform-infra-v1.7.1...terraform-infra-v1.8.0) (2026-03-09)


### Features

* add checkboxes to plan and destroy to the terraform destroy workflow ([#888](https://github.com/prefapp/features/issues/888)) ([8536d7d](https://github.com/prefapp/features/commit/8536d7d266bf5e8ea540361704d1ffd8a81e9b44))

## [1.7.1](https://github.com/prefapp/features/compare/terraform-infra-v1.7.0...terraform-infra-v1.7.1) (2026-01-23)


### Bug Fixes

* **terraform-infra:** update git diff for PR ([#803](https://github.com/prefapp/features/issues/803)) ([fe6e42a](https://github.com/prefapp/features/commit/fe6e42a23f6b045549fbed436892a64acf8c8a92))

## [1.7.0](https://github.com/prefapp/features/compare/terraform-infra-v1.6.0...terraform-infra-v1.7.0) (2025-11-26)


### Features

* exclude files from terraform plan ([#762](https://github.com/prefapp/features/issues/762)) ([e448ad6](https://github.com/prefapp/features/commit/e448ad680a05d06cd4d2ad04ab050631cda5b7ba))

## [1.6.0](https://github.com/prefapp/features/compare/terraform-infra-v1.5.2...terraform-infra-v1.6.0) (2025-11-07)


### Features

* add files to terraform-infra ([#748](https://github.com/prefapp/features/issues/748)) ([c9a9b12](https://github.com/prefapp/features/commit/c9a9b12318964b0393b40c98db541ef0cee5155f))

## [1.5.2](https://github.com/prefapp/features/compare/terraform-infra-v1.5.1...terraform-infra-v1.5.2) (2025-10-20)


### Bug Fixes

* add missing backends.tf to terraform-infra package ([#732](https://github.com/prefapp/features/issues/732)) ([4ca10c2](https://github.com/prefapp/features/commit/4ca10c267701f71bcae37a1e0d124fa81e5293a2))

## [1.5.1](https://github.com/prefapp/features/compare/terraform-infra-v1.5.0...terraform-infra-v1.5.1) (2025-10-15)


### Bug Fixes

* remove duplicate action output ([#730](https://github.com/prefapp/features/issues/730)) ([5130784](https://github.com/prefapp/features/commit/5130784caa7d15ab6f378abc6ad5b8f3b0dea0dd))

## [1.5.0](https://github.com/prefapp/features/compare/terraform-infra-v1.4.1...terraform-infra-v1.5.0) (2025-10-03)


### Features

* add cardinality tfstate infra ([#706](https://github.com/prefapp/features/issues/706)) ([43a10bf](https://github.com/prefapp/features/commit/43a10bf80a3e312bb3373287c432b38d254cfabe))

## [1.4.1](https://github.com/prefapp/features/compare/terraform-infra-v1.4.0...terraform-infra-v1.4.1) (2025-09-22)


### Bug Fixes

* fixes for github action workflows ([f727563](https://github.com/prefapp/features/commit/f7275633bbb192c4d5943d7417a722a418e3f9b1))
* refactoring for exit conditions ([becf82e](https://github.com/prefapp/features/commit/becf82e2690b206e1d498f1cddcb74f70106e2de))
* terraform destroy ([#694](https://github.com/prefapp/features/issues/694)) ([f5b3246](https://github.com/prefapp/features/commit/f5b3246dcb63fb2f698ebccc7eb6aae90de2376b))

## [1.4.0](https://github.com/prefapp/features/compare/terraform-infra-v1.3.2...terraform-infra-v1.4.0) (2025-09-10)


### Features

* update terraform infra workflows ([5d04d04](https://github.com/prefapp/features/commit/5d04d0436e4ce9310614ea4cc25f487f31e006f9))

## [1.3.2](https://github.com/prefapp/features/compare/terraform-infra-v1.3.1...terraform-infra-v1.3.2) (2025-09-05)


### Bug Fixes

* bootstrap script and cloudformation role ([#674](https://github.com/prefapp/features/issues/674)) ([f54fbb1](https://github.com/prefapp/features/commit/f54fbb18ff73e9885e6fb6a80bd3226d61657dcd))

## [1.3.1](https://github.com/prefapp/features/compare/terraform-infra-v1.3.0...terraform-infra-v1.3.1) (2025-09-05)


### Bug Fixes

* app-token step ([#669](https://github.com/prefapp/features/issues/669)) ([6bcd020](https://github.com/prefapp/features/commit/6bcd02020263f35d7addf0487d1acbf58c7fc76d))

## [1.3.0](https://github.com/prefapp/features/compare/terraform-infra-v1.2.0...terraform-infra-v1.3.0) (2025-09-04)


### Features

* update to terraform-infra template with tested code from bootstrap repo ([#659](https://github.com/prefapp/features/issues/659)) ([91d6882](https://github.com/prefapp/features/commit/91d68822c0803227d8ba70e3c7b1a59f931fc711))

## [1.2.0](https://github.com/prefapp/features/compare/terraform-infra-v1.1.0...terraform-infra-v1.2.0) (2025-08-27)


### Features

* include option to not wait for inputs in terraform commands ([#655](https://github.com/prefapp/features/issues/655)) ([49ea634](https://github.com/prefapp/features/commit/49ea634865a4e9a538154fc80b4504e105ea58b8))
* new validation structure ([#635](https://github.com/prefapp/features/issues/635)) ([7e3f1cb](https://github.com/prefapp/features/commit/7e3f1cbd35af1d333a7f965dcce965975c371f92))

## [1.1.0](https://github.com/prefapp/features/compare/terraform-infra-v1.0.0...terraform-infra-v1.1.0) (2025-08-07)


### Features

* Add new feature for Terraform infrastructure ([#598](https://github.com/prefapp/features/issues/598)) ([f3ff30e](https://github.com/prefapp/features/commit/f3ff30edb35a8eecbfdc2185fb2af10e0b52f514))
