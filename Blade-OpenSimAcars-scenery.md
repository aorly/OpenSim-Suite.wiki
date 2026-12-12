[OpenSimAcars](https://github.com/aorly/OpenSim-Suite/wiki/OpenSimAcars) · [All templates](https://github.com/aorly/OpenSim-Suite/wiki/Blade) · [Original file](https://github.com/aorly/OpenSim-Suite/blob/de1d9725b9b53b9f276ca0e2cc85ee66ff556c63/modules/OpenSimAcars/Resources/views/scenery.blade.php)

`modules/OpenSimAcars/Resources/views/scenery.blade.php`

View reference `opensimacars::scenery`

```blade
@extends('app')

@section('title', 'Installed Scenery · OpenSim ACARS')

@section('content')
<div class="container py-4" style="max-width:980px;">
    @include('opensimacars::partials.scenery-tab')
</div>
@endsection
```
