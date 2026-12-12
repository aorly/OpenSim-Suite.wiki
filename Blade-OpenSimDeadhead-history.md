[OpenSimDeadhead](https://github.com/aorly/OpenSim-Suite/wiki/OpenSimDeadhead) · [All templates](https://github.com/aorly/OpenSim-Suite/wiki/Blade) · [Original file](https://github.com/aorly/OpenSim-Suite/blob/1095fc4c2d992ab6cf552878981c12244bac72b7/modules/OpenSimDeadhead/Resources/views/history.blade.php)

`modules/OpenSimDeadhead/Resources/views/history.blade.php`

View reference `opensimdeadhead::history`

```blade
<div class="jjs-table"><table><thead><tr><th scope="col">Receipt</th><th scope="col">Journey</th><th scope="col">Fare</th><th scope="col">Completed UTC</th><th scope="col">Audit</th></tr></thead><tbody>@forelse($history as $trip)<tr><th scope="row">#{{ $trip->id }}@if(isset($pending))<small>{{ optional($trip->pilot)->name_private }}</small>@endif</th><td>{{ $trip->origin }} to {{ $trip->destination }}</td><td>{{ number_format($trip->amount_minor/(10**($trip->pricing['precision']??2)),$trip->pricing['precision']??2) }} {{ $trip->currency }}<small>{{ $trip->points_cost }} balance points</small></td><td>{{ $trip->completed_at->utc()->format('d M Y H:i') }}</td><td><details><summary>{{ $trip->points_synced_at?'Recorded · points synced':(app(\Modules\OpenSimCore\Services\CapabilityRegistry::class)->resolve('pilot.points') ? 'Recorded · points pending' : 'Recorded') }}</summary><p>Quote: {{ $trip->quote_id }}<br>Pilot debit: {{ $trip->debit_id ?: 'No charge' }}<br>Airline credit: {{ $trip->credit_id ?: 'No charge' }}<br>Points event: {{ $trip->points_event_id }}</p></details></td></tr>@empty<tr><td colspan="5">No completed journeys yet.</td></tr>@endforelse</tbody></table></div>
```
