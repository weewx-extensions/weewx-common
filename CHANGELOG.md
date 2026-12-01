# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [0.2.0]

- Add the shared configure-mode `Configurator`, so the extensions that ship a standalone
  configurator (subscribe, publish) drive their add-from, update-from, replace-with, remove, export,
  print-configspec, create-example and validate actions from one implementation.
- `add_common_options` takes the input flag name but always binds the shared `conf` attribute, so
  an extension can use `--config` or `--conf`.
- `--print-configspec` writes the registered spec and `--create-example` the example; `--enable`
  works without a subcommand type.
- A missing configuration section is reported by the configurator instead of raising `KeyError`.
- Bump the shared API sentinel to `WEEWX_COMMON_API = (1, 2)`.

## [0.1.0]

- Seed: add the generic structure-only configuration validation core (`weewx_common`) and its unit
  tests, plus the `stop_on_validation_errors` policy helper.

- Add the shared API sentinel `WEEWX_COMMON_API = (1, 0)` with the import-time fail-loudly consumer
  check, mirroring the mqttcommon pattern.
