[OpenSimThemes](https://github.com/aorly/OpenSim-Suite/wiki/OpenSimThemes) · [All templates](https://github.com/aorly/OpenSim-Suite/wiki/Blade) · [Original file](https://github.com/aorly/OpenSim-Suite/blob/09ed68c388e6c82c3c3037f6a655763135a50b40/modules/OpenSimThemes/Resources/themes/horizon/downloads/index.blade.php)

`modules/OpenSimThemes/Resources/themes/horizon/downloads/index.blade.php`

View reference `Horizon / downloads.index`

```blade
@extends('app')
@section('title', trans_choice('common.download',2))
@section('content')
    @include('flash::message')
    <div class="hz-line">
        <h1>{{ trans_choice('common.download',2) }}</h1>
        @if(count($grouped_files??[]))
            @include('horizon-filter',['hint'=>'Find a download'])
        @endif
    </div>
    <div id="hz-results" class="hz-library">
        @forelse($grouped_files??[] as $group=>$files)
            <section class="hz-panel" data-file-group>
                <h2>{{ $group }}</h2>
                @include('downloads.table',['files'=>$files])
            </section>
        @empty
            <p class="hz-panel">@lang('downloads.none')</p>
        @endforelse
    </div>
@endsection
```
