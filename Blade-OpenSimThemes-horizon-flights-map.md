[OpenSimThemes](https://github.com/aorly/OpenSim-Suite/wiki/OpenSimThemes) · [All templates](https://github.com/aorly/OpenSim-Suite/wiki/Blade) · [Original file](https://github.com/aorly/OpenSim-Suite/blob/adf2bdf2441234130a3ed4df6be7a776821e9c10/modules/OpenSimThemes/Resources/themes/horizon/flights/map.blade.php)

`modules/OpenSimThemes/Resources/themes/horizon/flights/map.blade.php`

View reference `Horizon / flights.map`

```blade
@section('css')
    @parent
    <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/leaflet@1.7.1/dist/leaflet.css">
@endsection
<div id="map" aria-label="Flight route" style="position:relative;overflow:hidden;width:100%;height:clamp(320px,55vh,600px)"></div>
@section('scripts')
    @parent
    <script>
        const routeColors = getComputedStyle(document.getElementById('map'));
        phpvms.map.render_route_map({
            route_points: @json($map_features['route_points']),
            planned_route_line: @json($map_features['planned_route_line']),
            metar_wms: @json(config('map.metar_wms')),
            circle_color: routeColors.getPropertyValue('--action').trim() || '#056093',
            flightplan_route_color: routeColors.getPropertyValue('--night').trim() || '#172a44'
        });
    </script>
@endsection
```
