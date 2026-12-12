Install the matching Core and feature versions together. Enable the partners you need and run their migrations. Go to **Admin → OpenSim Suite → Optional integrations** at `/admin/opensim`. Connected means the modules registered their services. It does not certify the availability of aircraft data, completed bookings or a working scheduler.

| Feature | Optional partner | Benefit |
| --- | --- | --- |
| Loadsheet | Hangar | Warn when a load exceeds the configured cabin size |
| Loadsheet | Standplan | Show the pilot's gate pair alongside the booking |
| Charter | Hangar | Cap passenger capacity by configured seats and use reference weight when stock weight is missing |
| Deadhead | Operations | Apply jumpseat points costs |
| Reposition | Operations | Apply aircraft transfer points costs |
| Roster | Operations | Reconcile assignment points on completion and reversal |
| Challenges | Operations | Reconcile event points when progress changes |
| Logbook | Operations | Show points per accepted report |

Travel records its points event in the same transaction as the journal and movement. Operations reconciles after commit. Keep phpVMS hourly tasks running for retries. Trips taken without an active points connection are excluded from later deductions. Before updating, review older unsynced receipts with no recorded points event separately.
