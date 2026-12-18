# Change log
All notable changes to this project will be documented in this file.
This project adheres to [Semantic Versioning](http://semver.org/).

## [Unreleased]

## [5.0.0] - 2026-12-18
### Breaking
- require PHP >= 7.1 (PHP 7.0 support is dropped)
- require `voku/html-min` 5.x (was 4.4.x); compressed output changes, e.g. the optional `<html>` start tag is now omitted
### Changed
- allow `voku/simple-cache` 6.x (PHP >= 8.0) next to 4.x (5.0.0 is skipped: it declares PHP >= 7.0 but needs PHP >= 7.1)
- include the installed `voku/html-min` version in the render cache key, so output cached by another html-min version (e.g. after `composer update`) is not reused
### Internal
- CI moved to GitHub Actions: PHPUnit on PHP 8.1, 8.2, 8.3 and 8.5 (PHPUnit 13), syntax checks on PHP 7.1 - 7.3
- dependency updates via Renovate

## [4.0.2] - 2021-01-05
### Added
- add support for Twig 3.*


## [4.0.1] - 2020-03-26
### Changed
- removed support for Twig 1.*
### Added
- add support for Twig 2.*


## [4.0.0] - 2019-11-24
### Changed
- update "HtmlMin" from v3 -> v4
### Added
- use caching for compressed results


## [3.0.0] - 2017-12-23
### Changed
- update "HtmlMin" from v2 -> v3

-> this is a breaking change without API-changes - but the requirement 
   from HtmlMin has been changes (it no longer requires "Portable UTF8")


## [2.0.0] - 2017-12-03
### Changed
- drop support for PHP < 7.0
- use "strict_types"


## [1.0.2] - 2017-03-18
### Changed
- remove tests-directory ".gitattributes" when installing via composer
- fix compatibility with PHP 5.3 / 5.4


## [1.0.1] - 2017-03-18
### Changed
- use dependency injection


## [1.0.0] - 2017-03-18
### Changed
- init (fork from https://github.com/nochso/html-compress-twig/)

