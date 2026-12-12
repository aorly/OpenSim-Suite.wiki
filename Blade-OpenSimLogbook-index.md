[OpenSimLogbook](https://github.com/aorly/OpenSim-Suite/wiki/OpenSimLogbook) · [All templates](https://github.com/aorly/OpenSim-Suite/wiki/Blade) · [Original file](https://github.com/aorly/OpenSim-Suite/blob/adf2bdf2441234130a3ed4df6be7a776821e9c10/modules/OpenSimLogbook/Resources/views/index.blade.php)

`modules/OpenSimLogbook/Resources/views/index.blade.php`

View reference `pilotlogbook::index`

```blade
@extends('app')
@section('title','Pilot logbook')
@section('content')
@include('pilotlogbook::history')
@endsection
```
