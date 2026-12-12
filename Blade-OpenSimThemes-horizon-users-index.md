[OpenSimThemes](https://github.com/aorly/OpenSim-Suite/wiki/OpenSimThemes) · [All templates](https://github.com/aorly/OpenSim-Suite/wiki/Blade) · [Original file](https://github.com/aorly/OpenSim-Suite/blob/09ed68c388e6c82c3c3037f6a655763135a50b40/modules/OpenSimThemes/Resources/themes/horizon/users/index.blade.php)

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
