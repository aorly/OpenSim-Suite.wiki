[OpenSimLogbook](https://github.com/aorly/OpenSim-Suite/wiki/OpenSimLogbook) · [All templates](https://github.com/aorly/OpenSim-Suite/wiki/Blade) · [Original file](https://github.com/aorly/OpenSim-Suite/blob/de1d9725b9b53b9f276ca0e2cc85ee66ff556c63/modules/OpenSimLogbook/Resources/views/index.blade.php)

`modules/OpenSimLogbook/Resources/views/index.blade.php`

View reference `pilotlogbook::index`

```blade
@extends('app')
@section('title','Pilot logbook')
@section('content')
@include('pilotlogbook::history')
@endsection
```
