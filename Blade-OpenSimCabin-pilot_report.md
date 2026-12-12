[OpenSimCabin](https://github.com/aorly/OpenSim-Suite/wiki/OpenSimCabin) · [All templates](https://github.com/aorly/OpenSim-Suite/wiki/Blade) · [Original file](https://github.com/aorly/OpenSim-Suite/blob/de1d9725b9b53b9f276ca0e2cc85ee66ff556c63/modules/OpenSimCabin/Resources/views/pilot_report.blade.php)

`modules/OpenSimCabin/Resources/views/pilot_report.blade.php`

View reference `paxexperience::pilot_report`

```blade
@extends('app')
@section('title', 'Pilot cabin reports')
@section('content')
<h1>Pilot cabin reports</h1><p>Estimated feedback, not measured passenger satisfaction.</p>
@forelse($reviews as $review)<section class="card mb-3"><div class="card-body"><h2 class="h4">{{ $review->dpt_airport_id }} → {{ $review->arr_airport_id }}</h2><p>{{ $review->satisfaction_score }}/100 · {{ $review->landing_rating }}</p></div></section>@empty<p>No reviewed flights yet.</p>@endforelse {{ $reviews->links() }}
@endsection
```
