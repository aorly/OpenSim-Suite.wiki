Run these commands from this repository, with the original airline source and a separate pristine phpVMS source tree available locally:

```text
python tools/audit.py --repo PATH_TO_AIRLINE_SOURCE --stock PATH_TO_STOCK_PHPVMS --output compatibility.json
php tests/core.php PATH_TO_STOCK_PHPVMS
php tests/features.php PATH_TO_STOCK_PHPVMS
php tests/integrations.php PATH_TO_STOCK_PHPVMS
php tests/features.php PATH_TO_STOCK_PHPVMS OpenSimDeadhead
php tests/features.php PATH_TO_STOCK_PHPVMS OpenSimReposition
php tests/features.php PATH_TO_STOCK_PHPVMS OpenSimCharter
php tests/features.php PATH_TO_STOCK_PHPVMS OpenSimOperations
php tests/features.php PATH_TO_STOCK_PHPVMS OpenSimChallenges
php tests/features.php PATH_TO_STOCK_PHPVMS OpenSimAcars
python tools/test_packaging.py
python tools/build.py --output NEW_FOUNDATION_ZIP_PATH
python tools/build.py --module OpenSimCrewlink --output NEW_CREWLINK_ZIP_PATH
```

The PHP checks need the stock project's installed Composer dependencies and PDO SQLite. They cover provider boot, isolated database fixtures, feature migrations, route metadata, ownership, award rollback, cabin idempotency, ledger failure rollback, charter booking, runway checks and Blade compilation. They do not prove a complete HTTP/MySQL installation or visual compatibility. Packages contain a single module directory compatible with the standard phpVMS uploader; install OpenSimCore first. The packaging command never overwrites existing archives. Use python tools/build.py --full-suite --output NEW_SUITE_ZIP_PATH for the combined development archive.

Preserve original source and asset notices. The migration inventory is not a blanket redistribution licence. Do not copy production data, credentials, navigation databases or unrelated modules into this package.

### Refresh the Wiki

Run `python tools/build_wiki.py NEW_EMPTY_DIRECTORY` after committing source changes. Review the generated Markdown before copying it into the Wiki checkout. Preserve unrelated pages. Review renamed or retired templates separately.

[Full README](https://github.com/aorly/OpenSim-Suite/blob/b382347f2c3e76e86303c3c7bbe8a3c7bdf8f788/README.md) · [Compatibility audit](https://github.com/aorly/OpenSim-Suite/blob/b382347f2c3e76e86303c3c7bbe8a3c7bdf8f788/compatibility.json)
