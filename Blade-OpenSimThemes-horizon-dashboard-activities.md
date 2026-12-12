[OpenSimThemes](https://github.com/aorly/OpenSim-Suite/wiki/OpenSimThemes) · [All templates](https://github.com/aorly/OpenSim-Suite/wiki/Blade) · [Original file](https://github.com/aorly/OpenSim-Suite/blob/adf2bdf2441234130a3ed4df6be7a776821e9c10/modules/OpenSimThemes/Resources/themes/horizon/dashboard/activities.blade.php)

`modules/OpenSimThemes/Resources/themes/horizon/dashboard/activities.blade.php`

View reference `Horizon / dashboard.activities`

```blade
@php
    $sections=[
        'pilot.assignments'=>['Assignments','opensimroster.index','calendar3'],
        'charter.missions'=>['Charters','opensimcharter.index','briefcase'],
        'pilot.challenges'=>['Events and tours','opensimchallenges.index','flag'],
        'crew.pairing'=>['Shared cockpit','sharedcockpit.index','people'],
    ];
@endphp
@foreach($sections as $source=>[$heading,$routeName,$icon])
    @continue(empty($activity[$source]) || $activity[$source]->isEmpty() || !app('router')->has($routeName))
    <section class="hz-panel hz-activity">
        <div class="hz-line"><h2><i class="bi bi-{{ $icon }}"></i> {{ $heading }}</h2><a href="{{ route($routeName) }}">View all ↗</a></div>
        @foreach($activity[$source] as $entry)
            @if($source==='charter.missions')
                <a href="{{ route('opensimcharter.show',$entry->id) }}">
                    <strong>{{ $entry->title }}</strong>
                    <span>{{ $entry->dpt_airport_id }} → {{ $entry->arr_airport_id }} · {{ $entry->aircraft?->registration }} {{ $entry->aircraft?->icao }}</span>
                    <small>{{ $entry->status==='open'?'Open charter':'Assigned to you' }}</small>
                </a>
            @elseif($source==='pilot.challenges')
                <a href="{{ route($routeName) }}"><strong>{{ $entry->title }}</strong>
                    <span>{{ substr($entry->start_date,0,10) }} – {{ substr($entry->end_date,0,10) }} UTC</span>
                </a>
            @elseif($source==='pilot.assignments')
                <a href="{{ route($routeName) }}"><strong>{{ $entry->flight_ident }} · {{ $entry->departure }} → {{ $entry->arrival }}</strong>
                    <span>Due {{ substr($entry->ends_at,0,16) }} UTC</span>
                </a>
            @else
                <a href="{{ route($routeName) }}"><strong>{{ $entry->dpt_airport_id }} → {{ $entry->arr_airport_id }} · {{ $entry->required_role }}</strong>
                    <span>{{ $entry->simulator }} · {{ substr((string)$entry->departure_time,0,16) }} UTC</span>
                </a>
            @endif
        @endforeach
    </section>
@endforeach
```
