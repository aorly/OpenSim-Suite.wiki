[OpenSimAcars](https://github.com/aorly/OpenSim-Suite/wiki/OpenSimAcars) · [All templates](https://github.com/aorly/OpenSim-Suite/wiki/Blade) · [Original file](https://github.com/aorly/OpenSim-Suite/blob/74a81d80eaa2e1d7a9200825c7d9ac740beea20b/modules/OpenSimAcars/Resources/views/scenery.blade.php)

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
