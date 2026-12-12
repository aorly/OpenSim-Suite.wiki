[OpenSimCabin](https://github.com/aorly/OpenSim-Suite/wiki/OpenSimCabin) · [All templates](https://github.com/aorly/OpenSim-Suite/wiki/Blade) · [Original file](https://github.com/aorly/OpenSim-Suite/blob/74a81d80eaa2e1d7a9200825c7d9ac740beea20b/modules/OpenSimCabin/Resources/views/show.blade.php)

`modules/OpenSimCabin/Resources/views/show.blade.php`

View reference `paxexperience::show`

```blade
@extends('app')
@section('title', 'Cabin review')
@section('content')
<h1>{{ $review->dpt_airport_id }} → {{ $review->arr_airport_id }}</h1><p>Simulated cabin feedback · {{ $review->satisfaction_score }}/100 estimated</p>
<section class="card"><div class="card-body"><h2 class="h4">{{ $review->landing_rating }}</h2><p>{{ $review->purser_report }}</p><p>Cargo condition: {{ $review->cargo_condition }}</p></div></section>
@endsection
```
