[OpenSimCabin](https://github.com/aorly/OpenSim-Suite/wiki/OpenSimCabin) · [All templates](https://github.com/aorly/OpenSim-Suite/wiki/Blade) · [Original file](https://github.com/aorly/OpenSim-Suite/blob/65645fad82c8c239de55ad8b8848fc58c5cd5828/modules/OpenSimCabin/Resources/views/show.blade.php)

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
