[OpenSimThemes](https://github.com/aorly/OpenSim-Suite/wiki/OpenSimThemes) · [All templates](https://github.com/aorly/OpenSim-Suite/wiki/Blade) · [Original file](https://github.com/aorly/OpenSim-Suite/blob/09ed68c388e6c82c3c3037f6a655763135a50b40/modules/OpenSimThemes/Resources/themes/horizon/flights/index.blade.php)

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
    @auth
        @if(app()->bound('horizon.desk') && request()->routeIs('frontend.flights.index'))
            @php($station=auth()->user()->curr_airport_id ?: auth()->user()->home_airport_id)
            @if($station)
                @include('dashboard.departures',['current_airport'=>$station,'departures'=>app('horizon.desk')->departures(auth()->user(),$station),'finder'=>true])
            @endif
        @endif
    @endauth
    <details class="hz-panel hz-filters" id="schedule" open>
        <summary><i class="bi bi-sliders"></i> @lang('flights.search')</summary>
        @include('flights.search')
    </details>
    <div class="hz-panel">
        @if(count($flights))
            @include('flights.route-map',['scheduleMap'=>true,'options'=>['page'=>$flights->getCollection()->map(fn($item)=>['flight'=>$item])]])
        @endif
        <div class="table-responsive">@include('flights.table')</div>
        {{ $flights->withQueryString()->links('pagination.bootstrap-5') }}
    </div>
    @if(setting('bids.block_aircraft',false))
        @include('flights.bids_aircraft')
    @endif
@endsection
@include('flights.scripts')
```
