# Changelog

## [1.0.22](https://github.com/agilecustoms/terraform-aws-ci-builder/compare/v1.0.21...v1.0.22) (2026-12-26)

### Miscellaneous

* release@v7 instead of the beta channel ([6ea80b7](https://github.com/agilecustoms/terraform-aws-ci-builder/commit/6ea80b7a66f7d21a19c39ce0beae1edccc79ddb6))


## [1.0.21](https://github.com/agilecustoms/terraform-aws-ci-builder/compare/v1.0.20...v1.0.21) (2026-12-21)

### Build System

* lefthook.yml maps changed files to lint and test targets ([1c352a1](https://github.com/agilecustoms/terraform-aws-ci-builder/commit/1c352a1f574fdf1a419dcd0d9832ee5ebcf115dc))
* lint target renamed to lint-tf [skip ci] ([b6d2824](https://github.com/agilecustoms/terraform-aws-ci-builder/commit/b6d282481553d42e3fdc22d062ac111ae7da0054))


## [1.0.20](https://github.com/agilecustoms/terraform-aws-ci-builder/compare/v1.0.19...v1.0.20) (2026-12-19)

### Miscellaneous

* release@beta to test release v7 ([beb6fb4](https://github.com/agilecustoms/terraform-aws-ci-builder/commit/beb6fb479dd535e7fb0e14dd289528c76aec6909))


## [1.0.19](https://github.com/agilecustoms/terraform-aws-ci-builder/compare/v1.0.18...v1.0.19) (2026-12-19)

### Build System

* floating-tags false in .release.yml instead of the workflow input ([55ee096](https://github.com/agilecustoms/terraform-aws-ci-builder/commit/55ee0962a1aac9c867d39c5b09afbb211bcb0b4e))


## [1.0.18](https://github.com/agilecustoms/terraform-aws-ci-builder/compare/v1.0.17...v1.0.18) (2026-12-19)

### Build System

* release@v6 instead of the beta channel ([a31c3f9](https://github.com/agilecustoms/terraform-aws-ci-builder/commit/a31c3f9cab63e6fdb1c084d2a82422dfc7c4b8da))


## [1.0.17](https://github.com/agilecustoms/terraform-aws-ci-builder/compare/v1.0.16...v1.0.17) (2026-12-18)

### Build System

* .release.yml replaces .releaserc.json, release@beta ([520d46b](https://github.com/agilecustoms/terraform-aws-ci-builder/commit/520d46bd5e127d94c84f0d1eede82ebbafd112c1))


## [1.0.16](https://github.com/agilecustoms/terraform-aws-ci-builder/compare/v1.0.15...v1.0.16) (2026-12-16)

### Dependencies update

* release with GitHub App instead of PAT GH_PUBLIC_RELEASES_TOKEN ([a8b6d73](https://github.com/agilecustoms/terraform-aws-ci-builder/commit/a8b6d7318ac76cf7fd52ef12424c05a6acbabf4a))

### Documentation

* AGENTS.md says how changes reach users, placeholders rule moved to code-standards [skip ci] ([e01cfd0](https://github.com/agilecustoms/terraform-aws-ci-builder/commit/e01cfd0be42b2e7bc5b23fdac4b90065940fc01a))
* AGENTS.md sections in rule 003 order [skip ci] ([b2535f2](https://github.com/agilecustoms/terraform-aws-ci-builder/commit/b2535f21d767446080e9790099bea63c407e7d48))


## [1.0.15](https://github.com/agilecustoms/terraform-aws-ci-builder/compare/v1.0.14...v1.0.15) (2026-11-27)

### Documentation

* AGENTS.md w/o pointer to shared rules, implicit by directory hierarchy ([3e3a470](https://github.com/agilecustoms/terraform-aws-ci-builder/commit/3e3a4708720cdef7b60cb49c763ff71b44055a17))
* md reference-style links, grouped at the bottom [skip ci] ([76816aa](https://github.com/agilecustoms/terraform-aws-ci-builder/commit/76816aa2003fd7136fbc0986fc23ac396aaa8b45))
* wrap md lines at 120 chars [skip ci] ([1a4d5ee](https://github.com/agilecustoms/terraform-aws-ci-builder/commit/1a4d5ee9ca10eb27a86a54ce0805feafa8013fe1))


## [1.0.14](https://github.com/agilecustoms/terraform-aws-ci-builder/compare/v1.0.13...v1.0.14) (2026-11-26)

### Documentation

* README structure (rule 002), AGENTS.md with internals ([6c06fca](https://github.com/agilecustoms/terraform-aws-ci-builder/commit/6c06fca655ec8ca606ccb6bf81ec5e71c75479e6))


## [1.0.13](https://github.com/agilecustoms/terraform-aws-ci-builder/compare/v1.0.12...v1.0.13) (2026-11-24)

### Dependencies update

* terraform test (plan-only), builder policy must stay read-only ([77ca7cd](https://github.com/agilecustoms/terraform-aws-ci-builder/commit/77ca7cd33f09e015db6c7ee03d78a8e2cef76564))


## [1.0.12](https://github.com/agilecustoms/terraform-aws-ci-builder/compare/v1.0.11...v1.0.12) (2026-11-19)

### Dependencies update

* .releaserc.json same as gha-release: build: releases a patch, 'Dependencies update' section ([88dd472](https://github.com/agilecustoms/terraform-aws-ci-builder/commit/88dd472f9889bc59e5e6b09a29a61d5fab8fb8db))
* make targets lint, test-tf-validate, test-tf, deps-*; pre-commit hook runs make lint ([2d9812c](https://github.com/agilecustoms/terraform-aws-ci-builder/commit/2d9812c3c27296f1e8c6e6b8dc05225962505234))


## [1.0.11](https://github.com/agilecustoms/terraform-aws-ci-builder/compare/v1.0.10...v1.0.11) (2026-11-11)

### Miscellaneous

* rename CI step to Terraform validate [skip ci] ([66df28f](https://github.com/agilecustoms/terraform-aws-ci-builder/commit/66df28f8bce4ffd2a90991ef7e881a419b78c6ac))
* rename Validate-infra job to Validate (infra-only repo) [skip ci] ([e978958](https://github.com/agilecustoms/terraform-aws-ci-builder/commit/e978958310fbc407e36ac0240da238449a2e4989))
* tflint (all rules), typed and documented variables, variables.tf ([e76e547](https://github.com/agilecustoms/terraform-aws-ci-builder/commit/e76e54770987f022472feb0e6dc1a70c28d76bf1))
* unify .gitignore sections [skip ci] ([8662859](https://github.com/agilecustoms/terraform-aws-ci-builder/commit/86628598354534e82f4be1d5529867d1bdb4358c))


## [1.0.10](https://github.com/agilecustoms/terraform-aws-ci-builder/compare/v1.0.9...v1.0.10) (2026-10-09)

### Miscellaneous

* update GitHub actions to latest versions ([294385b](https://github.com/agilecustoms/terraform-aws-ci-builder/commit/294385b040e4c2bc862c147fda37bb6df1794ade))


## [1.0.9](https://github.com/agilecustoms/terraform-aws-ci-builder/compare/v1.0.8...v1.0.9) (2026-02-01)

### Miscellaneous

* get rid of npm-extra-deps ([f2db782](https://github.com/agilecustoms/terraform-aws-ci-builder/commit/f2db7824922dce2de99ca75087e09429bc47e29c))


## [1.0.8](https://github.com/agilecustoms/terraform-aws-ci-builder/compare/v1.0.7...v1.0.8) (2026-01-20)

### Miscellaneous

* use actions/checkout@v6 ([fb4133b](https://github.com/agilecustoms/terraform-aws-ci-builder/commit/fb4133b64e09b3ebdd47b7ceca0b1a406695e4ba))


## [1.0.7](https://github.com/agilecustoms/terraform-aws-ci-builder/compare/v1.0.6...v1.0.7) (2026-01-13)

### Miscellaneous

* use new checkout action for Build phase ([346df4f](https://github.com/agilecustoms/terraform-aws-ci-builder/commit/346df4f1910f43e9b61c9d1d492bbae1af36164e))


## [1.0.6](https://github.com/agilecustoms/terraform-aws-ci-builder/compare/v1.0.5...v1.0.6) (2025-11-07)

### Miscellaneous

* rename job ([4f77224](https://github.com/agilecustoms/terraform-aws-ci-builder/commit/4f77224245004b864e9f2290307c36957d42e569))


## [1.0.5](https://github.com/agilecustoms/terraform-aws-ci-builder/compare/v1.0.4...v1.0.5) (2025-09-27)

### Miscellaneous

* unify build workflow ([25a1edc](https://github.com/agilecustoms/terraform-aws-ci-builder/commit/25a1edcac5f9678b50aeef8944b0dd6da92432db))


## [1.0.4](https://github.com/agilecustoms/terraform-aws-ci-builder/compare/v1.0.3...v1.0.4) (2025-08-22)

### Miscellaneous

* Release workflow uses GH environment 'release' for secrets ([35b3a56](https://github.com/agilecustoms/terraform-aws-ci-builder/commit/35b3a56c3e8e0fd625e3165af2575d67ffd9817f))


## [1.0.3](https://github.com/agilecustoms/terraform-aws-ci-builder/compare/v1.0.2...v1.0.3) (2025-07-27)

### Bug Fixes

* update documentation ([7171329](https://github.com/agilecustoms/terraform-aws-ci-builder/commit/7171329f0098a7cc8a296a1a835e65e6c7a4fd84))


## [1.0.2](https://github.com/agilecustoms/terraform-aws-ci-builder/compare/v1.0.1...v1.0.2) (2025-06-26)

* Update usage
* Add minimum Terraform and AWS provider versions

## [1.0.1](https://github.com/agilecustoms/terraform-aws-ci-builder/compare/v1.0.0...v1.0.1) (2025-06-26)

* Updated README
* Added LICENSE
* Added CHANGELOG
