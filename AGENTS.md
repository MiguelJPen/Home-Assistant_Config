# Repository instructions

Read and follow this file before making any modification in this repository. These instructions apply to the repository root and all subdirectories.

Before making any change, read both the [Home Assistant README](README.md) and the [ESPHome README](esphome/README.md) to understand the existing configuration and how the two systems interact.

## Documentation

Every change to code or configuration must include a corresponding documentation update in the same change.

- Update [README.md](README.md) for Home Assistant changes, including packages, automations, scripts, and integrations.
- Update [esphome/README.md](esphome/README.md) for ESPHome changes, including node configurations, shared packages, and C++ helpers.
- Update both READMEs when a change affects how Home Assistant and ESPHome work together.

Update the relevant topic or node section to reflect the change. Cover any affected behavior, dependencies, setup steps, or validation steps. Before finishing, review the diff to verify that the documentation matches the implementation.
