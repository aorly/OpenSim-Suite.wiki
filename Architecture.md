## Stock phpVMS first

OpenSimCore registers shared services and exposes the pilot menu and administrator diagnostics. Feature providers load their own routes, migrations and Blade namespaces. The menu checks registered routes. Keep authorization in the route middleware and controller.

* [Core services](https://github.com/aorly/OpenSim-Suite/tree/b382347f2c3e76e86303c3c7bbe8a3c7bdf8f788/modules/OpenSimCore/Services) cover the operating calendar, bookings, pilot fleet, current flight, private flights, station distances and travel ledger.
* [Capability registry](https://github.com/aorly/OpenSim-Suite/blob/b382347f2c3e76e86303c3c7bbe8a3c7bdf8f788/modules/OpenSimCore/Services/CapabilityRegistry.php) connects optional providers. Check for a missing provider before using it.
* [Airport reference](https://github.com/aorly/OpenSim-Suite/blob/b382347f2c3e76e86303c3c7bbe8a3c7bdf8f788/modules/OpenSimCore/Services/HostAirportReference.php) uses host airport records. The suite ships without AIRAC data. Charter operators supply their own permitted runway records.

## Pilot scenery

Add this link to a signed-in pilot profile where `$user` is the displayed pilot. The partial checks ownership and route availability.

```blade
@includeIf('opensimacars::partials.scenery-link', ['profileUser' => $user])
```

[Scenery inventory](https://github.com/aorly/OpenSim-Suite/wiki/Blade-OpenSimAcars-partials-scenery-tab) represents a pilot's simulator scan. [Nearest stand lookup](https://github.com/aorly/OpenSim-Suite/blob/b382347f2c3e76e86303c3c7bbe8a3c7bdf8f788/modules/OpenSimAcars/Services/AcarsAirportGeometryService.php) uses an optional `airport.geometry` provider. Inventory alone supplies no airport shapes.

## Optional React integration

Keep stock Blade pages available. Use authenticated server endpoints for personal data and apply the same ownership checks as the Blade page. Never embed a pilot API key in browser code.
