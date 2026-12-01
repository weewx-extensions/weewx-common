# AGENTS.md

Canonical home of the generic configuration-validation code shared by the WeeWX extensions
that need one. Extensions vendor copies of `bin/user/weewx_common.py`; this repository is the
only place that code is edited.

## Role & boundaries (the vendoring contract)

- `bin/user/weewx_common.py` and `bin/user/tests/unit/test_weewx_common.py` must stay **byte-identical**
  in this repository and in the adopting extensions.
- Never edit a consumer's copy; an installed station also carries copies (e.g. `weewx-data`), which are
  replaced by installs, not synced.
- Edit here, then from each consumer root:

  ```bash
  source .devenv
  commonrepos.sh          # copy the common-files.txt entries in
  commonrepos.sh --check  # report the ones that differ
  ```

- The consumers' analyze-test workflow compares their copies against `common-ref` (currently
  `v0`), so a stale copy fails the build.

## Layout

- `bin/user/weewx_common.py` — generic structure-only config validation (`ConfigValidator`,
  `validate_config`, `apply_stop_on_validation_errors`, knobs and hooks) and the generic
  configure-mode `Configurator` (add-from, update-from, replace-with, remove, export, print-configspec,
  create-example, validate) shared by the extensions that expose one.
- `bin/user/tests/unit/test_weewx_common.py` — unit tests.

## API

- `WEEWX_COMMON_VERSION = '0.2.0'`.
- `WEEWX_COMMON_API = (1, 2)` — bump when shared code consumers must have; each verifies it at import,
  so a stale copy fails loudly.
- `ConfigValidator`, `validate_config`, `apply_stop_on_validation_errors`, `Configurator`.

## Consumers

- [mqtt](https://github.com/weewx-mqtt/mqttcommon) keeps the MQTT client code shared by the
  weewx-mqtt extensions; it does not absorb this generic validation core (the shared home for it is
  this repository).
- [mqttsubscribe](../subscribe), [publish](../publish), [replicate](../replicate) adopt it as they
  move to the shared layer.
