# Breaking changes: 5 -> main

Compared: `5` (9181d89) -> `main` (f0426e6), generated 2026-12-07.

## Summary

The module now requires Silverstripe CMS recipe 6 and framework ^6.3.10, so it no longer installs on Silverstripe 4 or 5.

## Breaking changes

### Configuration

- `_config/database.legacy.yml`: the `classname_value_remapping` config (mapping `Geoip` to `Sunnysideup\Geoip\Geoip`) moved from `SilverStripe\ORM\DatabaseAdmin` to `SilverStripe\Dev\Command\DbBuild`. This is an adaptation to Silverstripe 6. It only works on Silverstripe 6. If you override or reference the old config key, move it to `DbBuild`.

### Composer

- `silverstripe/recipe-cms` constraint changed from `^4.0 || ^5.0` to `^6.0`. Silverstripe 4 and 5 sites can no longer use this branch. Upgrade the site to Silverstripe CMS 6 first.
- Added the requirement `silverstripe/framework: ^6.3.10`. Make sure the site's framework is at least 6.3.10.
