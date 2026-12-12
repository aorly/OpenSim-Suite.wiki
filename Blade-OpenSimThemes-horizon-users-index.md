[OpenSimThemes](https://github.com/aorly/OpenSim-Suite/wiki/OpenSimThemes) · [All templates](https://github.com/aorly/OpenSim-Suite/wiki/Blade) · [Original file](https://github.com/aorly/OpenSim-Suite/blob/adf2bdf2441234130a3ed4df6be7a776821e9c10/modules/OpenSimThemes/Resources/themes/horizon/users/index.blade.php)

`modules/OpenSimThemes/Resources/themes/horizon/users/index.blade.php`

View reference `Horizon / users.index`

```blade
@extends('app')
@section('title',trans_choice('common.pilot',2))
@section('content')
    <section class="hz-panel">
        <div class="hz-line">
            <h1>{{ trans_choice('common.pilot',2) }}</h1>
            @include('horizon-filter',['hint'=>'Filter pilots on this page'])
        </div>
        <div id="hz-results" class="table-responsive">@include('users.table')</div>
        {{ $users->withQueryString()->links('pagination.bootstrap-5') }}
    </section>
@endsection
```
