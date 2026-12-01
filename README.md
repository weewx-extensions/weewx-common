# weewx-common

The generic configuration-validation core and configure-mode actions shared by the WeeWX
extensions that need one.

It is not installed on its own; each adopting extension copies the module in through its own
common-files manifest, the same way [mqttcommon](https://github.com/weewx-mqtt/mqttcommon) carries
the MQTT client code shared by the weewx-mqtt extensions.

## Consumers

Do not edit the copy in an extension. Change the file here and pull it in:

```bash
commonrepos.sh           # copy bin/user/weewx_common.py and its tests in
commonrepos.sh --check   # report the ones that differ
```

`commonrepos.sh` lives in
[development-tools](https://github.com/weewx-extensions/development-tools/tree/master/tools) and
resolves this repository as its sibling (`WEEWX_COMMON_SRC` overrides the path).

## API

The module exposes:

- `WEEWX_COMMON_API = (1, 2)` — the shared-code API; consumers verify it at import and fail loudly
  when a stale copy is loaded.
- `WEEWX_COMMON_VERSION = '0.2.0'`.
- `ConfigValidator` — reusable structural validator (knobs, hooks, `_check_items`,
  `_validate_sections`, `_validate_unknown_subsection`, `_resolve_reserved_subsection_name`, and
  the `_validate_templated_subsection` / `_validate_nested_templated_subsection` hooks).
- `validate_config(...)` — module-level entry point for validating one section.
- `apply_stop_on_validation_errors(...)` — the `stop_on_validation_errors` policy.
- `Configurator` — the configure-mode actions (add-from, update-from, replace-with, remove, export,
  print-configspec, create-example, validate). An extension supplies the section name, the spec
  that `--print-configspec` writes, the example that `--create-example` writes, and its section
  validator. `add_common_options` takes the extension's input flag name (`--conf` or `--config`)
  and always binds the shared `conf` attribute.

The optional typed layer (`apply_value_type_validation`) is not shared yet; it stays in the
extension that adopted it.

## Development

```bash
source .devenv
export PYTHONPATH="$WEEWX_PYTHONPATH"
pytest bin/user/tests/unit
verify.sh   # the full pre-commit gate
```
