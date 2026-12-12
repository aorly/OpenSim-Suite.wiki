[OpenSimThemes](https://github.com/aorly/OpenSim-Suite/wiki/OpenSimThemes) · [All templates](https://github.com/aorly/OpenSim-Suite/wiki/Blade) · [Original file](https://github.com/aorly/OpenSim-Suite/blob/06557b0891b92470dd9e6277c46d88d22ed81e65/modules/OpenSimThemes/Resources/themes/horizon/horizon-context.blade.php)

`modules/OpenSimThemes/Resources/themes/horizon/horizon-context.blade.php`

View reference `Horizon / horizon-context`

```blade
@php
    $context = app(\Modules\OpenSimThemes\Services\PilotContext::class)->navigation(
        (string)request()->route()?->getName(), auth()->user(), [
            'flight'=>$flight??null, 'simbrief'=>$simbrief??null, 'pirep'=>$pirep??null,
            'airport'=>$airport??null, 'user'=>$user??null,
        ]);
@endphp
@if($context['actions'] || $context['description'])
    <nav class="hz-context" aria-label="Related pilot tools">
        @if($context['description'])
            <span class="hz-sub">{{ $context['description'] }}</span>
        @endif
        @foreach($context['actions'] as [$href,$caption,$symbol])
            <a href="{{ $href }}"><i aria-hidden="true" class="bi bi-{{ $symbol }}"></i> {{ $caption }}</a>
        @endforeach
    </nav>
@endif

@if(!empty($context['metrics']))
    @include('horizon-debrief')
@endif
```
