[OpenSimDispatch](https://github.com/aorly/OpenSim-Suite/wiki/OpenSimDispatch) · [All templates](https://github.com/aorly/OpenSim-Suite/wiki/Blade) · [Original file](https://github.com/aorly/OpenSim-Suite/blob/b382347f2c3e76e86303c3c7bbe8a3c7bdf8f788/modules/OpenSimDispatch/Resources/views/layout.blade.php)

`modules/OpenSimDispatch/Resources/views/layout.blade.php`

View reference `opensimdispatch::layout`

```blade
@extends('app')
@section('css')@include('opensimdispatch::style')@endsection
@section('scripts') @parent @include('opensimdispatch::script') @endsection
@section('content')<div class="jgd"><header class="jgd-heading"><div><p class="jgd-eyebrow">FREE ROUTE DISPATCH</p><h1>Build your own departure.</h1><p>Choose a route and an eligible aircraft. Prepare the plan in SimBrief.</p></div><a href="{{ route('frontend.flights.bids') }}">My bookings <i class="fas fa-arrow-right" aria-hidden="true"></i></a></header>
@if($errors->any())<div class="jgd-error" role="alert"><h2>Check your dispatch</h2><ul>@foreach($errors->all() as $error)<li>{{ $error }}</li>@endforeach</ul></div>@endif
@yield('dispatch')
</div>@endsection
```
