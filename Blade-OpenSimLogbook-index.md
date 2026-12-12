[OpenSimLogbook](https://github.com/aorly/OpenSim-Suite/wiki/OpenSimLogbook) · [All templates](https://github.com/aorly/OpenSim-Suite/wiki/Blade) · [Original file](https://github.com/aorly/OpenSim-Suite/blob/738176b928326bf9d30ce29eb96330e75ddf9e2b/modules/OpenSimLogbook/Resources/views/index.blade.php)

`modules/OpenSimLogbook/Resources/views/index.blade.php`

View reference `pilotlogbook::index`

```blade
@extends('app')
@section('title','Pilot logbook')
@section('content')
@include('pilotlogbook::history')
@endsection
```
