[OpenSimThemes](https://github.com/aorly/OpenSim-Suite/wiki/OpenSimThemes) · [All templates](https://github.com/aorly/OpenSim-Suite/wiki/Blade) · [Original file](https://github.com/aorly/OpenSim-Suite/blob/adf2bdf2441234130a3ed4df6be7a776821e9c10/modules/OpenSimThemes/Resources/themes/horizon/livemap/index.blade.php)

`modules/OpenSimThemes/Resources/themes/horizon/livemap/index.blade.php`

View reference `Horizon / livemap.index`

```blade
@extends('app')
@section('title',__('common.livemap'))
@section('content')
    <section class="hz-panel hz-live">
        <div class="hz-line">
            <h1>@lang('common.livemap')</h1>
            <button type="button" class="btn btn-secondary" hidden id="hz-expand">Full screen</button>
        </div>
        {{ Widget::liveMap() }}
    </section>
    <script>
    (()=>{
        const control=document.getElementById('hz-expand'), panel=control.closest('section');
        if(!document.fullscreenEnabled) return;
        control.hidden=false;
        control.onclick=()=>document.fullscreenElement?document.exitFullscreen():panel.requestFullscreen();
        document.addEventListener('fullscreenchange',()=>{
            control.textContent=document.fullscreenElement?'Exit full screen':'Full screen';
            window.dispatchEvent(new Event('resize'));
        });
    })();
    </script>
@endsection
```
