[OpenSimThemes](https://github.com/aorly/OpenSim-Suite/wiki/OpenSimThemes) · [All templates](https://github.com/aorly/OpenSim-Suite/wiki/Blade) · [Original file](https://github.com/aorly/OpenSim-Suite/blob/b382347f2c3e76e86303c3c7bbe8a3c7bdf8f788/modules/OpenSimThemes/Resources/themes/horizon/home.blade.php)

`modules/OpenSimThemes/Resources/themes/horizon/home.blade.php`

View reference `Horizon / home`

```blade
@extends('app')
@section('title', __('home.welcome.title'))
@section('content')
    <section class="hz-hero hz-home">
        @include('horizon-sky')
        <div><span class="hz-eyebrow">Virtual airline</span>
            <h1>{{ config('app.name') }}</h1>
            @auth
                <a class="btn" href="{{ route('frontend.dashboard.index') }}">My dashboard ↗</a>
            @else
                <a class="btn" href="{{ url('/register') }}">Join the crew ↗</a>
            @endauth
            <a class="hz-bids" href="{{ route('frontend.livemap.index') }}">Live map</a>
        </div>
    </section>
    <section class="hz-panel">
        <div class="hz-line"><h2>@lang('common.newestpilots')</h2><a href="{{ route('frontend.pilots.index') }}">All pilots ↗</a></div>
        <div class="hz-crew">
            @forelse($users as $user)
                <a href="{{ route('frontend.profile.show',$user->id) }}">
                    <img src="{{ $user->avatar?->url ?: $user->gravatar(88) }}" width="44" height="44" alt="">
                    <span>{{ $user->name_private }}<small>{{ $user->home_airport_id }}</small></span>
                </a>
            @empty
                <p>No pilots have joined yet.</p>
            @endforelse
        </div>
    </section>
@endsection
```
