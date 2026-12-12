[OpenSimThemes](https://github.com/aorly/OpenSim-Suite/wiki/OpenSimThemes) · [All templates](https://github.com/aorly/OpenSim-Suite/wiki/Blade) · [Original file](https://github.com/aorly/OpenSim-Suite/blob/de1d9725b9b53b9f276ca0e2cc85ee66ff556c63/modules/OpenSimThemes/Resources/themes/horizon/flights/index.blade.php)

`modules/OpenSimThemes/Resources/themes/horizon/flights/index.blade.php`

View reference `Horizon / flights.index`

```blade
@extends('app')
@section('title',trans_choice('common.flight',2))
@section('content')
    <div class="hz-line"><h1>Find a flight</h1>@include('flights.nav')</div>
    @if(app()->bound('horizon.desk'))
        <nav class="hz-context" aria-label="Flight options">
            @foreach((app('horizon.desk')->groups()['Choose a flight']??[]) as $name=>[$title,$icon])
                <a href="{{ route($name) }}"><i class="bi bi-{{ $icon }}"></i> {{ $title }}</a>
            @endforeach
        </nav>
    @endif
    <details class="hz-panel hz-filters" open>
        <summary><i class="bi bi-sliders"></i> @lang('flights.search')</summary>
        @include('flights.search')
    </details>
    <div class="hz-panel">
        <div class="table-responsive">@include('flights.table')</div>
        {{ $flights->withQueryString()->links('pagination.bootstrap-5') }}
    </div>
    @if(setting('bids.block_aircraft',false))
        @include('flights.bids_aircraft')
    @endif
@endsection
@include('flights.scripts')
```
