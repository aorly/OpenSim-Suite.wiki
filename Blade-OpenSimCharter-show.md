[OpenSimCharter](https://github.com/aorly/OpenSim-Suite/wiki/OpenSimCharter) · [All templates](https://github.com/aorly/OpenSim-Suite/wiki/Blade) · [Original file](https://github.com/aorly/OpenSim-Suite/blob/65645fad82c8c239de55ad8b8848fc58c5cd5828/modules/OpenSimCharter/Resources/views/show.blade.php)

`modules/OpenSimCharter/Resources/views/show.blade.php`

View reference `opensimcharter::show`

```blade
@extends('app')
@section('title','Charter briefing')
@section('content')
<div class="container">
<a href="{{ route('opensimcharter.index') }}">All charters</a>
<h1>{{ $mission->title }}</h1>
<h3>{{ $mission->dpt_airport_id }} → {{ $mission->arr_airport_id }} · {{ $mission->aircraft?->registration }} {{ $mission->aircraft?->icao }}</h3>
<p>{{ $mission->clean_description }}</p>
<p>{{ $mission->pax_count }} passengers · {{ $mission->cargo_kg }} kg cargo · {{ $mission->flight_time_est }}</p>
@foreach($errors->all() as $error)<p role="alert">{{ $error }}</p>@endforeach
@if($mission->status==='open')
@forelse($mission->data_quality_issues as $issue)
<p>{{ $issue }}</p>
@empty
<form method="post" action="{{ route('opensimcharter.accept',$mission->id) }}">@csrf
<button class="btn btn-primary">Reserve charter</button></form>
@endforelse
@if(\Illuminate\Support\Facades\Route::has('opensimdeadhead.index'))
<a href="{{ route('opensimdeadhead.index',['destination'=>$mission->dpt_airport_id]) }}">Jumpseat to departure</a>
@endif
@else
<a href="{{ route('frontend.flights.bids') }}">My bookings</a>
@if($mission->status==='accepted')
<form method="post" action="{{ route('opensimcharter.cancel',$mission->id) }}">@csrf
<button class="btn btn-secondary">Release charter and booking</button></form>
@endif
@endif
</div>
@endsection
```
