# Changelog

## Unreleased

### Changed

* Require Python 3.11.5 or newer so patched dependencies can be installed.

### Fixed

* Remove the artist mypy exclusions by correcting overlay, polar axes, and progress-label types without changing chart output (#86).
* Update Pillow, Soup Sieve, filelock, and Tornado in the lockfile to address all 60 open Dependabot alerts.
* Update Jupyter Server to address the additional vulnerability found by dependency auditing.

## [0.5.0](https://github.com/giocaizzi/btc-cycles/compare/v0.4.1...v0.5.0) (2026-10-11)


### Added

* add alt-coin overlay on BTC halving cycle chart ([1749203](https://github.com/giocaizzi/btc-cycles/commit/1749203a78c768176ab6ae6e8d7b21066488e500))
* switch default data source to coinmarketcap-free ([8404e9e](https://github.com/giocaizzi/btc-cycles/commit/8404e9e61db9e6b49a6e5c74c72363cbf233b420))
* switch default data source to coinmarketcap-free ([b619ec9](https://github.com/giocaizzi/btc-cycles/commit/b619ec926c933dc3c07a2d445f36fe506c3674dd))


### Fixed

* **source:** pass cryptocompare api_key and surface empty responses ([79f05d5](https://github.com/giocaizzi/btc-cycles/commit/79f05d5943f7f137d947bf510681efb17d0273b1))
