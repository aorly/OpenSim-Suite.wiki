[OpenSimLogbook](https://github.com/aorly/OpenSim-Suite/wiki/OpenSimLogbook) · [All templates](https://github.com/aorly/OpenSim-Suite/wiki/Blade) · [Original file](https://github.com/aorly/OpenSim-Suite/blob/06557b0891b92470dd9e6277c46d88d22ed81e65/modules/OpenSimLogbook/Resources/views/index.blade.php)

`modules/OpenSimLogbook/Resources/views/index.blade.php`

View reference `pilotlogbook::index`

```blade
@extends('app')
@section('title','Pilot logbook')
@section('content')
@include('pilotlogbook::history')
@endsection
```
