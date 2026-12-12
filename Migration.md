## Migration checklist

Restore a backup into staging first. Disable old providers before enabling replacements to avoid duplicate routes, jobs and writes. Compare bookings, balances, awards and report counts before and after the switch. Rollback preserves historical rows. Restore the matching backup for a full reversal.

The table describes source ports. A successful fresh installation does not establish compatibility with every existing database.

| Previous module | Replacement | Scope |
|---|---|---|
| `JetsGoTheme` | [OpenSimOperations](https://github.com/aorly/OpenSim-Suite/wiki/OpenSimOperations) | Points, work orders, defects and hourly automation extracted from the theme. |
| `JetsGoAssignments` | [OpenSimRoster](https://github.com/aorly/OpenSim-Suite/wiki/OpenSimRoster) | Connected monthly assignments with eligibility checks and accepted-report reconciliation |
| `JetsGoDispatch` | [OpenSimDispatch](https://github.com/aorly/OpenSim-Suite/wiki/OpenSimDispatch) | Private free-route bookings, local airport lookup, fare capacity and aircraft checks |
| `JetsGoFleet` | [OpenSimHangar](https://github.com/aorly/OpenSim-Suite/wiki/OpenSimHangar) | Fleet registry, airline selection, aircraft profiles, photo uploads and subfleet templates |
| `JetsGoJumpseat` | [OpenSimDeadhead](https://github.com/aorly/OpenSim-Suite/wiki/OpenSimDeadhead) | Pilot jumpseat quotes, passenger movement and receipts |
| `JetsGoTransfers` | [OpenSimReposition](https://github.com/aorly/OpenSim-Suite/wiki/OpenSimReposition) | Aircraft positioning to the pilot’s station, with eligibility checks and configurable fares |
| `CharterBoard` | [OpenSimCharter](https://github.com/aorly/OpenSim-Suite/wiki/OpenSimCharter) | Pilot mission board, private bookings, operator-entered runway screening, generation and administration |
| `GateAssignment` | [OpenSimStandplan](https://github.com/aorly/OpenSim-Suite/wiki/OpenSimStandplan) | Administrator-managed gates, paired stand requests, release and expiry against stock bookings |
| `CargoLoad` | [OpenSimLoadsheet](https://github.com/aorly/OpenSim-Suite/wiki/OpenSimLoadsheet) | Booking-based payload estimates, simulated consignments and private manifest history |
| `VAEvents` | [OpenSimChallenges](https://github.com/aorly/OpenSim-Suite/wiki/OpenSimChallenges) | Ordered tours, group flights and count or time targets. Review granted awards manually after reversal. |
| `SharedCockpit` | [OpenSimCrewlink](https://github.com/aorly/OpenSim-Suite/wiki/OpenSimCrewlink) | Shared cockpit pairing, stock Blade pages, migrations and ownership checks |
| `PaxExperience` | [OpenSimCabin](https://github.com/aorly/OpenSim-Suite/wiki/OpenSimCabin) | Estimated cabin feedback, stock Blade pages, private report access and repeatable generation |
| `PilotLogbook` | [OpenSimLogbook](https://github.com/aorly/OpenSim-Suite/wiki/OpenSimLogbook) | Accepted flight history, aircraft and monthly summaries; points are optional |
| `PilotPassport` | [OpenSimAtlas](https://github.com/aorly/OpenSim-Suite/wiki/OpenSimAtlas) | Passport stamps from accepted reports and suggestions from today’s operating calendar |
| `TypeRatingExams` | [OpenSimAcademy](https://github.com/aorly/OpenSim-Suite/wiki/OpenSimAcademy) | Administrator-configured exams, certificates and transactional linked-qualification awards |
| `JetsGoAcars` | [OpenSimAcars](https://github.com/aorly/OpenSim-Suite/wiki/OpenSimAcars) | Preserves desktop API paths and tables. Excludes the standalone updater and hosted navigation integration. Test desktop tracking before rollout. |
| `New` | [OpenSimThemes](https://github.com/aorly/OpenSim-Suite/wiki/OpenSimThemes) | Optional pilot website theme library. Horizon installs separately. |

[Pending checks by module](https://github.com/aorly/OpenSim-Suite/blob/06557b0891b92470dd9e6277c46d88d22ed81e65/suite.json)
