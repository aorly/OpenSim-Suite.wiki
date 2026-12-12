[OpenSimThemes](https://github.com/aorly/OpenSim-Suite/wiki/OpenSimThemes) · [All templates](https://github.com/aorly/OpenSim-Suite/wiki/Blade) · [Original file](https://github.com/aorly/OpenSim-Suite/blob/de1d9725b9b53b9f276ca0e2cc85ee66ff556c63/modules/OpenSimThemes/Resources/themes/horizon/horizon-debrief.blade.php)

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
        <small class="hz-sub">Cabin satisfaction comes from the simulated cabin review.</small>
    @endif
</section>
```
