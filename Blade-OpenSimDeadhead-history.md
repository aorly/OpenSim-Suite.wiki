[OpenSimDeadhead](https://github.com/aorly/OpenSim-Suite/wiki/OpenSimDeadhead) · [All templates](https://github.com/aorly/OpenSim-Suite/wiki/Blade) · [Original file](https://github.com/aorly/OpenSim-Suite/blob/65645fad82c8c239de55ad8b8848fc58c5cd5828/modules/OpenSimDeadhead/Resources/views/history.blade.php)

`modules/OpenSimDeadhead/Resources/views/history.blade.php`

View reference `opensimdeadhead::history`

```blade
<div class="jjs-table"><table><thead><tr><th scope="col">Receipt</th><th scope="col">Journey</th><th scope="col">Fare</th><th scope="col">Completed UTC</th><th scope="col">Audit</th></tr></thead><tbody>@forelse($history as $trip)<tr><th scope="row">#{{ $trip->id }}@if(isset($pending))<small>{{ optional($trip->pilot)->name_private }}</small>@endif</th><td>{{ $trip->origin }} to {{ $trip->destination }}</td><td>{{ number_format($trip->amount_minor/(10**($trip->pricing['precision']??2)),$trip->pricing['precision']??2) }} {{ $trip->currency }}<small>{{ $trip->points_cost }} balance points</small></td><td>{{ $trip->completed_at->utc()->format('d M Y H:i') }}</td><td><details><summary>{{ $trip->points_synced_at?'Recorded · points synced':($trip->points_recorded_at ? 'Recorded · points pending' : 'Recorded') }}</summary><p>Quote: {{ $trip->quote_id }}<br>Pilot debit: {{ $trip->debit_id ?: 'No charge' }}<br>Airline credit: {{ $trip->credit_id ?: 'No charge' }}<br>Points event: {{ $trip->points_event_id }}</p></details></td></tr>@empty<tr><td colspan="5">No completed journeys yet.</td></tr>@endforelse</tbody></table></div>
```
