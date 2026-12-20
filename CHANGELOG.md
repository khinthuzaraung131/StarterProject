# Changelog

## [0.3.0](https://github.com/khinthuzaraung131/StarterProject/compare/devopslab-api-v0.2.0...devopslab-api-v0.3.0) (2026-12-20)


### Features

* **deploy:** blue-green releases with automated rollback ([#40](https://github.com/khinthuzaraung131/StarterProject/issues/40)) ([eebe1fe](https://github.com/khinthuzaraung131/StarterProject/commit/eebe1fe76d5da7bfde16d02f0f0ec8b99c0f7869))
* **deploy:** migrate the database from the pipeline, behind a production gate ([#24](https://github.com/khinthuzaraung131/StarterProject/issues/24)) ([d9af42e](https://github.com/khinthuzaraung131/StarterProject/commit/d9af42e104979f9980c57193c6004203185085f1))
* enforce non-null product subtitle in Phase 3 contract ([#29](https://github.com/khinthuzaraung131/StarterProject/issues/29)) ([4f05ca8](https://github.com/khinthuzaraung131/StarterProject/commit/4f05ca83d76ffa48a35c87159ebd2ab54289b5d8))
* **ops:** fault-injection switch for release drills ([#38](https://github.com/khinthuzaraung131/StarterProject/issues/38)) ([2957f0b](https://github.com/khinthuzaraung131/StarterProject/commit/2957f0bd8e11ca69c58b3b1139196dd1b1720560))
* **ops:** prometheus metrics and a business-rule counter ([#42](https://github.com/khinthuzaraung131/StarterProject/issues/42)) ([d042606](https://github.com/khinthuzaraung131/StarterProject/commit/d0426066dc6eae39c2e4ad4c999ef57d3b487d58))
* **ops:** structured JSON logs with correlation id ([#41](https://github.com/khinthuzaraung131/StarterProject/issues/41)) ([2f73f16](https://github.com/khinthuzaraung131/StarterProject/commit/2f73f1626d8243798cf02fbb241a67f6efb4f05c))
* **pricing:** add ListPrice and SalePrice (expand) ([#34](https://github.com/khinthuzaraung131/StarterProject/issues/34)) ([c052820](https://github.com/khinthuzaraung131/StarterProject/commit/c052820d5231fc0e42f0e989c04169f3eda96650))
* **pricing:** sale price and list price (migrate) ([#37](https://github.com/khinthuzaraung131/StarterProject/issues/37)) ([411383b](https://github.com/khinthuzaraung131/StarterProject/commit/411383bb4402bbd343226bbe837ee30e46966053))
* **product-subtitle:** add nullable Subtitle column to Products (expand) ([#27](https://github.com/khinthuzaraung131/StarterProject/issues/27)) ([79172c5](https://github.com/khinthuzaraung131/StarterProject/commit/79172c5c6e8c80857d3103118ae6920cedb9330d))
* **product-subtitle:** backfill and read/write Subtitle with Name fallback (migrate) ([#28](https://github.com/khinthuzaraung131/StarterProject/issues/28)) ([c0d37b3](https://github.com/khinthuzaraung131/StarterProject/commit/c0d37b3267c35f7e9fa28c2b94822a4007ac4736))


### Bug Fixes

* default missing product subtitle to name on create ([#31](https://github.com/khinthuzaraung131/StarterProject/issues/31)) ([573f789](https://github.com/khinthuzaraung131/StarterProject/commit/573f789abffbb528ffdf48bab43c27a21f306529))
* **deploy:** export IMAGE before compose ps in verify-backward-compat.sh ([#26](https://github.com/khinthuzaraung131/StarterProject/issues/26)) ([1e178ce](https://github.com/khinthuzaraung131/StarterProject/commit/1e178ce66cba1337b4b32ce461bdbd98bb4a1b44))
* **deploy:** resolve full sha256 digest in running-image.sh ([#25](https://github.com/khinthuzaraung131/StarterProject/issues/25)) ([bc742b0](https://github.com/khinthuzaraung131/StarterProject/commit/bc742b0f7132c705aa760de26126cfd50b2249a4))
* report the release version at / ([3261908](https://github.com/khinthuzaraung131/StarterProject/commit/3261908be7a60d728b2b99e5eaf620b668b5c6e5))

## [0.2.0](https://github.com/khinthuzaraung131/StarterProject/compare/devopslab-api-v0.1.0...devopslab-api-v0.2.0) (2026-11-21)


### Features

* show the environment name at / ([be07b7d](https://github.com/khinthuzaraung131/StarterProject/commit/be07b7d11906bab661a545837d59550d31918908))
* show the environment name at / ([67b90b1](https://github.com/khinthuzaraung131/StarterProject/commit/67b90b1cccd2a8628d39deb5618540475583ac59))
