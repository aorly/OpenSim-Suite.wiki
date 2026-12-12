[OpenSimThemes](https://github.com/aorly/OpenSim-Suite/wiki/OpenSimThemes) · [All templates](https://github.com/aorly/OpenSim-Suite/wiki/Blade) · [Original file](https://github.com/aorly/OpenSim-Suite/blob/29db630bfdea0b78b7a2b70b5d0fe3e964e35964/modules/OpenSimThemes/Resources/themes/horizon/pireps/index.blade.php)

`modules/OpenSimThemes/Resources/themes/horizon/pireps/index.blade.php`

View reference `Horizon / pireps.index`

```blade
@extends('app')
@section('title',trans_choice('common.pirep',2))
@section('content')
    @include('flash::message')
    <section class="hz-panel">
        <div class="hz-line">
            <h1>{{ trans_choice('pireps.pilotreport',2) }}</h1>
            <a class="btn btn-primary" href="{{ route('frontend.pireps.create') }}"><i class="bi bi-plus-lg"></i> @lang('pireps.filenewpirep')</a>
        </div>
        @if(count($pireps))
            @include('horizon-filter',['hint'=>'Filter reports on this page'])
            <div class="table-responsive" id="hz-results">@include('pireps.table')</div>
        @else
            <p>No reports yet.</p>
            <a href="{{ route('frontend.flights.index') }}">Find your first flight →</a>
        @endif
    </section>
@endsection
```
