[OpenSimThemes](https://github.com/aorly/OpenSim-Suite/wiki/OpenSimThemes) · [All templates](https://github.com/aorly/OpenSim-Suite/wiki/Blade) · [Original file](https://github.com/aorly/OpenSim-Suite/blob/de1d9725b9b53b9f276ca0e2cc85ee66ff556c63/modules/OpenSimThemes/Resources/themes/horizon/flights/bids.blade.php)

`modules/OpenSimThemes/Resources/themes/horizon/flights/bids.blade.php`

View reference `Horizon / flights.bids`

```blade
@extends('app')
@section('title',trans_choice('flights.mybid',2))
@section('content')
    @include('flash::message')
    <section class="hz-panel">
        <div class="hz-line">
            <h2>{{ trans_choice('flights.mybid',2) }}</h2>
            <a href="{{ route('frontend.flights.index') }}">Find flights ↗</a>
        </div>
        @if(count($flights))
            <div class="table-responsive">@include('flights.table')</div>
        @else
            <p>You have no current bids.</p>
        @endif
    </section>
    @if(setting('bids.block_aircraft',false))
        @include('flights.bids_aircraft')
    @endif
@endsection
@include('flights.scripts')
```
