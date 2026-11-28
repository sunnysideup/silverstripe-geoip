# Upgrade to Silverstripe CMS 6

## Requirements

⚠️ BREAKING CHANGE: `silverstripe/recipe-cms` is now `^6.0` (previously `^4.0 || ^5.0`). The module no longer installs on Silverstripe CMS 4 or 5. Stay on the previous release if your project is not yet on CMS 6.

## Configuration

⚠️ BREAKING CHANGE: In `_config/database.legacy.yml`, the `classname_value_remapping` config now targets `SilverStripe\Dev\Command\DbBuild` instead of `SilverStripe\ORM\DatabaseAdmin`. The `Geoip` to `Sunnysideup\Geoip\Geoip` remapping is unchanged.

- If your project overrides or extends this config on `SilverStripe\ORM\DatabaseAdmin`, move it to `SilverStripe\Dev\Command\DbBuild`.
- Run `dev/build` after upgrading so the legacy class name remapping is applied.

## Other changes

- `composer.json`: `"extra"` changed from `[]` to `{}`, and indentation changed to 4 spaces. No functional impact.
- `.gitignore` added, ignoring `.agents/`.
- `docs/en/FINAL_REVIEW.md` added. The automated review found no SS5-only APIs, leftover upgrade markers or critical security issues.

**🚨 CRITICAL REVIEW REQUIRED: The diff changes only config and `composer.json`. No PHP files under `src/` were modified. Manually check `src/` for removed or changed SS6 APIs, and test the module in your project, before relying on this upgrade.**
