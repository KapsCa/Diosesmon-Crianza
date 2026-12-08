# Changelog

## [1.7.0](https://github.com/KapsCa/Diosesmon-Crianza/compare/Diosesmon-Crianza-v1.6.0...Diosesmon-Crianza-v1.7.0) (2026-12-08)


### Features

* **ci:** verify the published site actually serves the build ([56f1a54](https://github.com/KapsCa/Diosesmon-Crianza/commit/56f1a549a6405ef4fa8df8d9c58b9a76268ab3ee)), closes [#75](https://github.com/KapsCa/Diosesmon-Crianza/issues/75)
* **ci:** verify the published site actually serves the build, and pin the base path ([d251002](https://github.com/KapsCa/Diosesmon-Crianza/commit/d2510026d9ef57e05a84aa55b2e635715471d9ab))
* **ci:** wire the verification into the deploy, and pin the base path ([73c7e34](https://github.com/KapsCa/Diosesmon-Crianza/commit/73c7e345ba3112b70e7cfeb03f84f0ffea85385c)), closes [#75](https://github.com/KapsCa/Diosesmon-Crianza/issues/75)
* implement IVsMap guided breeding tool for Diosesmon ([8e9b89a](https://github.com/KapsCa/Diosesmon-Crianza/commit/8e9b89ab1e970454a02bd53b0dbd907fccf0ddb5))
* implement IVsMap guided breeding tool for Diosesmon ([f797067](https://github.com/KapsCa/Diosesmon-Crianza/commit/f797067a81b38d32ec03e5ae09b9ee0a0b0dbbc1))
* KapsCa brand header + vendored assets ([320bd6c](https://github.com/KapsCa/Diosesmon-Crianza/commit/320bd6c3728921866cf0be34ab0a1fa50c33e5b0))
* KapsCa brand header + vendored assets ([9b015b9](https://github.com/KapsCa/Diosesmon-Crianza/commit/9b015b9a4b2a5a84b8f9bed805053449a4aee873))
* sync the AI Studio generation into the team repository ([e81b03a](https://github.com/KapsCa/Diosesmon-Crianza/commit/e81b03a2a6984cb34ad4efc8c3f1ea7b16f7ecc9))
* sync the AI Studio generation into the team repository ([5158f9a](https://github.com/KapsCa/Diosesmon-Crianza/commit/5158f9a08258716a7ac5b190de0ef1bf9c42e5d5))
* **ui:** a full-bleed navbar, a session slot, and the flow on the presentation ([473c8b7](https://github.com/KapsCa/Diosesmon-Crianza/commit/473c8b7436eb4c8320eac378ff93c82eb844ea02)), closes [#76](https://github.com/KapsCa/Diosesmon-Crianza/issues/76)
* **ui:** open on a presentation screen, with a full-bleed navbar and a session slot ([b8fe71d](https://github.com/KapsCa/Diosesmon-Crianza/commit/b8fe71df3604aa85bdc45c1bb52ffd6f5be945e3))
* **ui:** open the app on a presentation screen with a call to action ([13881c1](https://github.com/KapsCa/Diosesmon-Crianza/commit/13881c1f18b6b8b9576ca4b7857bd3a8e5a9cefa)), closes [#76](https://github.com/KapsCa/Diosesmon-Crianza/issues/76)
* **ui:** replace the logo with the new egg and crown mark ([b0efc7d](https://github.com/KapsCa/Diosesmon-Crianza/commit/b0efc7dfb41fb71e5e13c9faec74a92516abdf9f))
* **ui:** replace the logo with the new egg and crown mark ([7e5eb1a](https://github.com/KapsCa/Diosesmon-Crianza/commit/7e5eb1a90a32ccc9be6f1254a2d3405692a129ba))


### Bug Fixes

* **ci:** exempt automated PRs at step level so the check runs always exist ([3421a6b](https://github.com/KapsCa/Diosesmon-Crianza/commit/3421a6bf43da9d39361bae968daff4e67a1e3bbf))
* **ci:** keep the approved-issue check reporting when the reference check fails ([0208a34](https://github.com/KapsCa/Diosesmon-Crianza/commit/0208a34ac4853a6b87acb442b218e81c653f602a))
* **ci:** make the type check actually run so the build cannot break silently ([e0a846e](https://github.com/KapsCa/Diosesmon-Crianza/commit/e0a846e2745a4a44ba8f0ccdf1a031ac0367375b))
* **ci:** make the type check actually run so the build cannot break silently ([1560517](https://github.com/KapsCa/Diosesmon-Crianza/commit/156051702113a88e4627757c5e16fe448a93ade8)), closes [#45](https://github.com/KapsCa/Diosesmon-Crianza/issues/45)
* **ci:** publish a real build to GitHub Pages instead of the raw source tree ([787b793](https://github.com/KapsCa/Diosesmon-Crianza/commit/787b793ba70b47d63ed1757b3439ff23cc90ded0))
* **ci:** publish a real build to GitHub Pages instead of the raw source tree ([6f3e2f1](https://github.com/KapsCa/Diosesmon-Crianza/commit/6f3e2f180fd18f3e00ca1443620366378f77cb50)), closes [#42](https://github.com/KapsCa/Diosesmon-Crianza/issues/42)
* **ci:** report the deploy verification only after it passes ([fd78a31](https://github.com/KapsCa/Diosesmon-Crianza/commit/fd78a31fb09774deb8179ea7380c1b5a83ffe292)), closes [#75](https://github.com/KapsCa/Diosesmon-Crianza/issues/75)
* **ci:** stop cancelling PR validation runs so a required check cannot be left cancelled ([3d6409f](https://github.com/KapsCa/Diosesmon-Crianza/commit/3d6409f79f24354b008f3d0412912c4f46a2c279))
* **ci:** stop cancelling PR validation runs so a required check cannot be left cancelled ([8c1de4c](https://github.com/KapsCa/Diosesmon-Crianza/commit/8c1de4c1576064894822b7c98805d9320a6003a7)), closes [#51](https://github.com/KapsCa/Diosesmon-Crianza/issues/51)
* **css:** stop the element rules from defeating every Tailwind utility ([6166c24](https://github.com/KapsCa/Diosesmon-Crianza/commit/6166c24142fc56077f60ce587122cd345b817431))
* remove unused imports in test files ([#2](https://github.com/KapsCa/Diosesmon-Crianza/issues/2)) ([896b181](https://github.com/KapsCa/Diosesmon-Crianza/commit/896b1816b700c148bde17c94dcfe0e83d3b0fc97))
* **ui:** read the release version from package.json instead of a stale footer literal ([9bd4690](https://github.com/KapsCa/Diosesmon-Crianza/commit/9bd46906f6f25a223aa89bd803965d0a1b7a3902))
* **ui:** read the release version from package.json instead of a stale footer literal ([7b3cd59](https://github.com/KapsCa/Diosesmon-Crianza/commit/7b3cd59d35b70072325b6fa091339aa67a6e82c8)), closes [#60](https://github.com/KapsCa/Diosesmon-Crianza/issues/60)

## [1.6.0](https://github.com/KapsCa/Diosesmon-Crianza/compare/v1.5.0...v1.6.0) (2026-11-06)


### Features

* KapsCa brand header + vendored assets ([320bd6c](https://github.com/KapsCa/Diosesmon-Crianza/commit/320bd6c3728921866cf0be34ab0a1fa50c33e5b0))
* KapsCa brand header + vendored assets ([9b015b9](https://github.com/KapsCa/Diosesmon-Crianza/commit/9b015b9a4b2a5a84b8f9bed805053449a4aee873))

## [1.5.0](https://github.com/KapsCa/Diosesmon-Crianza/compare/v1.4.0...v1.5.0) (2026-09-16)


### Features

* **ci:** verify the published site actually serves the build ([56f1a54](https://github.com/KapsCa/Diosesmon-Crianza/commit/56f1a549a6405ef4fa8df8d9c58b9a76268ab3ee)), closes [#75](https://github.com/KapsCa/Diosesmon-Crianza/issues/75)
* **ci:** verify the published site actually serves the build, and pin the base path ([d251002](https://github.com/KapsCa/Diosesmon-Crianza/commit/d2510026d9ef57e05a84aa55b2e635715471d9ab))
* **ci:** wire the verification into the deploy, and pin the base path ([73c7e34](https://github.com/KapsCa/Diosesmon-Crianza/commit/73c7e345ba3112b70e7cfeb03f84f0ffea85385c)), closes [#75](https://github.com/KapsCa/Diosesmon-Crianza/issues/75)


### Bug Fixes

* **ci:** report the deploy verification only after it passes ([fd78a31](https://github.com/KapsCa/Diosesmon-Crianza/commit/fd78a31fb09774deb8179ea7380c1b5a83ffe292)), closes [#75](https://github.com/KapsCa/Diosesmon-Crianza/issues/75)

## [1.4.0](https://github.com/KapsCa/Diosesmon-Crianza/compare/v1.3.4...v1.4.0) (2026-09-14)


### Features

* **ui:** a full-bleed navbar, a session slot, and the flow on the presentation ([473c8b7](https://github.com/KapsCa/Diosesmon-Crianza/commit/473c8b7436eb4c8320eac378ff93c82eb844ea02)), closes [#76](https://github.com/KapsCa/Diosesmon-Crianza/issues/76)
* **ui:** open on a presentation screen, with a full-bleed navbar and a session slot ([b8fe71d](https://github.com/KapsCa/Diosesmon-Crianza/commit/b8fe71df3604aa85bdc45c1bb52ffd6f5be945e3))
* **ui:** open the app on a presentation screen with a call to action ([13881c1](https://github.com/KapsCa/Diosesmon-Crianza/commit/13881c1f18b6b8b9576ca4b7857bd3a8e5a9cefa)), closes [#76](https://github.com/KapsCa/Diosesmon-Crianza/issues/76)


### Bug Fixes

* **css:** stop the element rules from defeating every Tailwind utility ([6166c24](https://github.com/KapsCa/Diosesmon-Crianza/commit/6166c24142fc56077f60ce587122cd345b817431))

## [1.3.4](https://github.com/KapsCa/Diosesmon-Crianza/compare/v1.3.3...v1.3.4) (2026-09-14)


### Bug Fixes

* **ui:** read the release version from package.json instead of a stale footer literal ([9bd4690](https://github.com/KapsCa/Diosesmon-Crianza/commit/9bd46906f6f25a223aa89bd803965d0a1b7a3902))
* **ui:** read the release version from package.json instead of a stale footer literal ([7b3cd59](https://github.com/KapsCa/Diosesmon-Crianza/commit/7b3cd59d35b70072325b6fa091339aa67a6e82c8)), closes [#60](https://github.com/KapsCa/Diosesmon-Crianza/issues/60)

## [1.3.3](https://github.com/KapsCa/Diosesmon-Crianza/compare/v1.3.2...v1.3.3) (2026-09-14)


### Bug Fixes

* **ci:** stop cancelling PR validation runs so a required check cannot be left cancelled ([3d6409f](https://github.com/KapsCa/Diosesmon-Crianza/commit/3d6409f79f24354b008f3d0412912c4f46a2c279))
* **ci:** stop cancelling PR validation runs so a required check cannot be left cancelled ([8c1de4c](https://github.com/KapsCa/Diosesmon-Crianza/commit/8c1de4c1576064894822b7c98805d9320a6003a7)), closes [#51](https://github.com/KapsCa/Diosesmon-Crianza/issues/51)

## [1.3.2](https://github.com/KapsCa/Diosesmon-Crianza/compare/v1.3.1...v1.3.2) (2026-09-14)


### Bug Fixes

* **ci:** make the type check actually run so the build cannot break silently ([e0a846e](https://github.com/KapsCa/Diosesmon-Crianza/commit/e0a846e2745a4a44ba8f0ccdf1a031ac0367375b))
* **ci:** make the type check actually run so the build cannot break silently ([1560517](https://github.com/KapsCa/Diosesmon-Crianza/commit/156051702113a88e4627757c5e16fe448a93ade8)), closes [#45](https://github.com/KapsCa/Diosesmon-Crianza/issues/45)

## [1.3.1](https://github.com/KapsCa/Diosesmon-Crianza/compare/v1.3.0...v1.3.1) (2026-09-14)


### Bug Fixes

* **ci:** publish a real build to GitHub Pages instead of the raw source tree ([787b793](https://github.com/KapsCa/Diosesmon-Crianza/commit/787b793ba70b47d63ed1757b3439ff23cc90ded0))
* **ci:** publish a real build to GitHub Pages instead of the raw source tree ([6f3e2f1](https://github.com/KapsCa/Diosesmon-Crianza/commit/6f3e2f180fd18f3e00ca1443620366378f77cb50)), closes [#42](https://github.com/KapsCa/Diosesmon-Crianza/issues/42)

## [1.3.0](https://github.com/KapsCa/Diosesmon-Crianza/compare/v1.2.1...v1.3.0) (2026-09-14)


### Features

* **ui:** replace the logo with the new egg and crown mark ([b0efc7d](https://github.com/KapsCa/Diosesmon-Crianza/commit/b0efc7dfb41fb71e5e13c9faec74a92516abdf9f))
* **ui:** replace the logo with the new egg and crown mark ([7e5eb1a](https://github.com/KapsCa/Diosesmon-Crianza/commit/7e5eb1a90a32ccc9be6f1254a2d3405692a129ba))

## [1.2.1](https://github.com/KapsCa/Diosesmon-Crianza/compare/v1.2.0...v1.2.1) (2026-09-13)


### Bug Fixes

* **ci:** exempt automated PRs at step level so the check runs always exist ([3421a6b](https://github.com/KapsCa/Diosesmon-Crianza/commit/3421a6bf43da9d39361bae968daff4e67a1e3bbf))
* **ci:** keep the approved-issue check reporting when the reference check fails ([0208a34](https://github.com/KapsCa/Diosesmon-Crianza/commit/0208a34ac4853a6b87acb442b218e81c653f602a))

## [1.2.0](https://github.com/KapsCa/Diosesmon-Crianza/compare/v1.1.0...v1.2.0) (2026-09-13)


### Features

* sync the AI Studio generation into the team repository ([e81b03a](https://github.com/KapsCa/Diosesmon-Crianza/commit/e81b03a2a6984cb34ad4efc8c3f1ea7b16f7ecc9))
* sync the AI Studio generation into the team repository ([5158f9a](https://github.com/KapsCa/Diosesmon-Crianza/commit/5158f9a08258716a7ac5b190de0ef1bf9c42e5d5))

## [1.1.0](https://github.com/KapsCa/Diosesmon-Crianza/compare/v1.0.0...v1.1.0) (2026-09-01)


### Features

* implement IVsMap guided breeding tool for Diosesmon ([8e9b89a](https://github.com/KapsCa/Diosesmon-Crianza/commit/8e9b89ab1e970454a02bd53b0dbd907fccf0ddb5))
* implement IVsMap guided breeding tool for Diosesmon ([f797067](https://github.com/KapsCa/Diosesmon-Crianza/commit/f797067a81b38d32ec03e5ae09b9ee0a0b0dbbc1))

## 1.0.0 (2026-08-28)


### Bug Fixes

* remove unused imports in test files ([#2](https://github.com/KapsCa/Diosesmon-Crianza/issues/2)) ([896b181](https://github.com/KapsCa/Diosesmon-Crianza/commit/896b1816b700c148bde17c94dcfe0e83d3b0fc97))

## Changelog

All notable changes to this project will be documented in this file.

See [Conventional Commits](https://conventionalcommits.org) for commit guidelines.
