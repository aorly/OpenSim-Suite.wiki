[OpenSimLogbook](https://github.com/aorly/OpenSim-Suite/wiki/OpenSimLogbook) · [All templates](https://github.com/aorly/OpenSim-Suite/wiki/Blade) · [Original file](https://github.com/aorly/OpenSim-Suite/blob/29db630bfdea0b78b7a2b70b5d0fe3e964e35964/modules/OpenSimLogbook/Resources/views/index.blade.php)

`modules/OpenSimLogbook/Resources/views/index.blade.php`

View reference `pilotlogbook::index`

```blade
@extends('app')
@section('title','Pilot logbook')
@section('content')
@include('pilotlogbook::history')
@endsection
```
