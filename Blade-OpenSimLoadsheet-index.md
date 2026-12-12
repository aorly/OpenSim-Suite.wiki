[OpenSimLoadsheet](https://github.com/aorly/OpenSim-Suite/wiki/OpenSimLoadsheet) · [All templates](https://github.com/aorly/OpenSim-Suite/wiki/Blade) · [Original file](https://github.com/aorly/OpenSim-Suite/blob/738176b928326bf9d30ce29eb96330e75ddf9e2b/modules/OpenSimLoadsheet/Resources/views/index.blade.php)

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
