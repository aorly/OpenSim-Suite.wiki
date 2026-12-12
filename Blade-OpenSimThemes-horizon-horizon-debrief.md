[OpenSimThemes](https://github.com/aorly/OpenSim-Suite/wiki/OpenSimThemes) · [All templates](https://github.com/aorly/OpenSim-Suite/wiki/Blade) · [Original file](https://github.com/aorly/OpenSim-Suite/blob/29db630bfdea0b78b7a2b70b5d0fe3e964e35964/modules/OpenSimThemes/Resources/themes/horizon/horizon-debrief.blade.php)

`modules/OpenSimThemes/Resources/themes/horizon/horizon-debrief.blade.php`

View reference `Horizon / horizon-debrief`

```blade
<section class="hz-panel mb-3">
    <h2>Flight debrief</h2>
    <dl class="hz-pilot-stats">
        @foreach($context['metrics'] as $metric=>$value)
            <div><dt>{{ $metric }}</dt><dd>{{ $value }}</dd></div>
        @endforeach
    </dl>
    @if(isset($context['metrics']['Cabin satisfaction']))
        <details class="mt-2">
            <summary>Simulated cabin review · {{ $context['cabin']['count'] }} passengers</summary>
            <p class="mt-2">{{ $context['cabin']['comment'] ?: 'No written feedback recorded.' }}</p>
            @if(isset($context['actions']['paxexperience.flight']))
                <a href="{{ $context['actions']['paxexperience.flight'][0] }}">Full cabin review →</a>
            @endif
        </details>
    @endif
</section>
```
