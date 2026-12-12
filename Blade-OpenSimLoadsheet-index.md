[OpenSimLoadsheet](https://github.com/aorly/OpenSim-Suite/wiki/OpenSimLoadsheet) · [All templates](https://github.com/aorly/OpenSim-Suite/wiki/Blade) · [Original file](https://github.com/aorly/OpenSim-Suite/blob/adf2bdf2441234130a3ed4df6be7a776821e9c10/modules/OpenSimLoadsheet/Resources/views/index.blade.php)

`modules/OpenSimLoadsheet/Resources/views/index.blade.php`

View reference `opensimloadsheet::index`

```blade
@extends('app')
@section('content')
<div class="container">
<h2>Cargo planner</h2>
@if(session('message'))<p role="status">{{ session('message') }}</p>@endif
@foreach($errors->all() as $error)<p role="alert">{{ $error }}</p>@endforeach
@include('opensimloadsheet::planner')
</div>
@endsection
```
