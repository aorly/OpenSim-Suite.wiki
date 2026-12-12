[OpenSimThemes](https://github.com/aorly/OpenSim-Suite/wiki/OpenSimThemes) · [All templates](https://github.com/aorly/OpenSim-Suite/wiki/Blade) · [Original file](https://github.com/aorly/OpenSim-Suite/blob/09ed68c388e6c82c3c3037f6a655763135a50b40/modules/OpenSimThemes/Resources/themes/horizon/flights/bids.blade.php)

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
