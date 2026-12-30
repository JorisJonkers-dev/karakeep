# Changelog

## [1.1.10](https://github.com/JorisJonkers-dev/karakeep/compare/v1.1.9...v1.1.10) (2026-12-30)


### Bug Fixes

* **ci:** cancel superseded runs and skip label events ([#47](https://github.com/JorisJonkers-dev/karakeep/issues/47)) ([51f35b8](https://github.com/JorisJonkers-dev/karakeep/commit/51f35b82206e10c9f3ecaa5bfa4e15df1b2b3ff6))
* **deps:** update getmeili/meilisearch docker tag to v1.57.0 ([#52](https://github.com/JorisJonkers-dev/karakeep/issues/52)) ([8dac630](https://github.com/JorisJonkers-dev/karakeep/commit/8dac63053c285836fcda53b1189286f95422a6c4))
* **deps:** update getmeili/meilisearch docker tag to v1.58.0 ([#56](https://github.com/JorisJonkers-dev/karakeep/issues/56)) ([6afe180](https://github.com/JorisJonkers-dev/karakeep/commit/6afe180eac0de91685a7bc330a0182047694d72f))
* **deps:** update getmeili/meilisearch docker tag to v1.59.0 ([#58](https://github.com/JorisJonkers-dev/karakeep/issues/58)) ([bce5696](https://github.com/JorisJonkers-dev/karakeep/commit/bce5696e60c68cc6b83941ba622fb870b0063a87))
* **deps:** update ghcr.io/karakeep-app/karakeep-chrome:release docker digest to 5c6a96e ([#68](https://github.com/JorisJonkers-dev/karakeep/issues/68)) ([9b4c175](https://github.com/JorisJonkers-dev/karakeep/commit/9b4c175cc9a0e00eb266ffbea46020a82a4fb3e8))
* **deps:** update ghcr.io/karakeep-app/karakeep-chrome:release docker digest to c3c6c4c ([#59](https://github.com/JorisJonkers-dev/karakeep/issues/59)) ([568ab6a](https://github.com/JorisJonkers-dev/karakeep/commit/568ab6a07d8066f3039f2cb0379d6132341ffa53))
* **deps:** update minor and patch dependencies ([#63](https://github.com/JorisJonkers-dev/karakeep/issues/63)) ([f22fd0d](https://github.com/JorisJonkers-dev/karakeep/commit/f22fd0d6f987fbbd351ea1e4396df6476bc8226f))

## [1.1.9](https://github.com/JorisJonkers-dev/karakeep/compare/v1.1.8...v1.1.9) (2026-11-17)


### Bug Fixes

* **deps:** update getmeili/meilisearch docker tag to v1.56.2 ([#49](https://github.com/JorisJonkers-dev/karakeep/issues/49)) ([936f2dc](https://github.com/JorisJonkers-dev/karakeep/commit/936f2dce0d01bd5c7719e57778cc35602acb550a))

## [1.1.8](https://github.com/JorisJonkers-dev/karakeep/compare/v1.1.7...v1.1.8) (2026-11-12)


### Bug Fixes

* **hygiene:** never cancel a run of the required hygiene checks ([#44](https://github.com/JorisJonkers-dev/karakeep/issues/44)) ([34bab48](https://github.com/JorisJonkers-dev/karakeep/commit/34bab48c7b9be544fb9db7a3b3a259eb576309b5))

## [1.1.7](https://github.com/JorisJonkers-dev/karakeep/compare/v1.1.6...v1.1.7) (2026-11-11)


### Bug Fixes

* **deps:** update litestream/litestream docker tag to v0.5.18 ([#39](https://github.com/JorisJonkers-dev/karakeep/issues/39)) ([ab71dab](https://github.com/JorisJonkers-dev/karakeep/commit/ab71dab922142021a4d304853b718737aeff5451))

## [1.1.6](https://github.com/JorisJonkers-dev/karakeep/compare/v1.1.5...v1.1.6) (2026-11-10)


### Bug Fixes

* **deps:** update getmeili/meilisearch docker tag to v1.56.0 ([#32](https://github.com/JorisJonkers-dev/karakeep/issues/32)) ([ee1e440](https://github.com/JorisJonkers-dev/karakeep/commit/ee1e440d54ce02692ea301ed859a99644889d96e))
* **deps:** update getmeili/meilisearch docker tag to v1.56.1 ([#37](https://github.com/JorisJonkers-dev/karakeep/issues/37)) ([9d42a2c](https://github.com/JorisJonkers-dev/karakeep/commit/9d42a2c07e1045d93127b763b999f9a366ecec4e))

## [1.1.5](https://github.com/JorisJonkers-dev/karakeep/compare/v1.1.4...v1.1.5) (2026-11-02)


### Bug Fixes

* **deploy:** reserve what karakeep-search uses ([#29](https://github.com/JorisJonkers-dev/karakeep/issues/29)) ([95c5211](https://github.com/JorisJonkers-dev/karakeep/commit/95c52113fe195006603cf733fc2bd19fdf3db5f8))

## [1.1.4](https://github.com/JorisJonkers-dev/karakeep/compare/v1.1.3...v1.1.4) (2026-11-01)


### Bug Fixes

* **deploy:** size karakeep and its search to what they use, and move the index off the cordoned Pi ([#27](https://github.com/JorisJonkers-dev/karakeep/issues/27)) ([681b8a2](https://github.com/JorisJonkers-dev/karakeep/commit/681b8a265e896f802a5cb2537114e552d7a99663))

## [1.1.3](https://github.com/JorisJonkers-dev/karakeep/compare/v1.1.2...v1.1.3) (2026-11-01)


### Bug Fixes

* **deploy:** request what karakeep-chrome uses, so it schedules beside the datastores ([#25](https://github.com/JorisJonkers-dev/karakeep/issues/25)) ([1a3fd23](https://github.com/JorisJonkers-dev/karakeep/commit/1a3fd2315131266e4e875aa0caf2df0b3d849688))

## [1.1.2](https://github.com/JorisJonkers-dev/karakeep/compare/v1.1.1...v1.1.2) (2026-10-22)


### Bug Fixes

* meilisearch upgrades its index on start, so a version bump no longer crash-loops it ([#18](https://github.com/JorisJonkers-dev/karakeep/issues/18)) ([f5dc0b3](https://github.com/JorisJonkers-dev/karakeep/commit/f5dc0b3c2d727b0f68a6c886dac9cde8c5248404))

## [1.1.1](https://github.com/JorisJonkers-dev/karakeep/compare/v1.1.0...v1.1.1) (2026-10-21)


### Miscellaneous Chores

* Renovate alone updates dependencies, so Dependabot's fallback goes ([#15](https://github.com/JorisJonkers-dev/karakeep/issues/15)) ([d9771c3](https://github.com/JorisJonkers-dev/karakeep/commit/d9771c32ed0ef6f0ee4028d1d28b9e4b262618ce))

## [1.1.0](https://github.com/JorisJonkers-dev/karakeep/compare/v1.0.1...v1.1.0) (2026-10-21)


### Features

* the images lock records each image's upstream version, and an upstream bump releases ([#10](https://github.com/JorisJonkers-dev/karakeep/issues/10)) ([40a1ebd](https://github.com/JorisJonkers-dev/karakeep/commit/40a1ebd1024fb2fa5638e83212df54129aa88500))

## [1.0.1](https://github.com/JorisJonkers-dev/karakeep/compare/v1.0.0...v1.0.1) (2026-10-18)


### Miscellaneous Chores

* release karakeep again, so its held chrome Canary runs under the longer deadline ([#5](https://github.com/JorisJonkers-dev/karakeep/issues/5)) ([ac49283](https://github.com/JorisJonkers-dev/karakeep/commit/ac49283205a31bc279264c5e9bacfb88908a6a4f))

## 1.0.0 (2026-10-17)


### Features

* karakeep, chrome and meilisearch under the restricted posture, with karakeep's state in Garage, and its Project Intent ([b06b2ad](https://github.com/JorisJonkers-dev/karakeep/commit/b06b2ad6881d5c3c206ab7213a9d4da5f9d215fb))
