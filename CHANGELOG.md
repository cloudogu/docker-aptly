# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.4.0-4] - 2026-12-03
### Changed
- Update base image to alpine 3.24.4 (#9)
  - The CA bundle no longer contains the distrusted roots "emSign ECC Root CA - G3" and "AAA Certificate Services"

## [1.4.0-3] - 2025-01-21
### Changed
- Changed nothing. Just a re-release to update all packages in the image

## [1.4.0-2] - 2024-09-18
### Changed
- Relicense to AGPL-3.0-only

## [1.4.0-1] - 2021-06-28
### Changed
- Update aptly to version 1.4.0 (#1)
- Change base image to alpine 3.14.0 (#1)
- Use "aptly" user and group instead of root (#1)
