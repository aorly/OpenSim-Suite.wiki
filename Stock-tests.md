## Stock installation check (12 December 2026)

Tested with unmodified phpVMS 7.0.13, the default Blade theme, PHP 8.3 and a separate MySQL 8.0.44 database. The test used seeded demo data and synthetic flight records.

1. Install the stock application and run its migrations. Extract the combined archive into modules, clear the application cache, enable OpenSimCore first and enable the feature modules. Run `php artisan migrate --force` and check that a second run has no pending migrations. The test schema grew from 60 to 121 tables.
2. Sign in and open **OpenSim** in the pilot menu. This single link groups enabled tools at `/opensim`. Edge checks passed on 41 pages at 1366 px and 21 pilot pages at 390 px. A pilot could not access the 20 tested admin pages.
3. Create and join a challenge. Submit and retry a synthetic ACARS flight, then approve, reject and reapprove it. One report and trace remained. Points and challenge progress moved from 212 and 100% to zero and back without duplication.
4. Exercise hourly jobs and charter generation. Missing runway data prevented generation. Synthetic runway and aircraft records enabled ten charters.
5. Reinstall the package over the populated test site and rerun migrations. The report, trace, challenge and points survived.

These checks cover the CLI installation and selected workflows. The browser installer, live simulator flight, production schema upgrade and remaining feature-specific forms still need separate testing. External weather requests failed certificate validation on the test host. TLS verification stayed enabled.
