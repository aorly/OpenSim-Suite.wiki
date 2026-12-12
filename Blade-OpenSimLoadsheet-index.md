[OpenSimLoadsheet](https://github.com/aorly/OpenSim-Suite/wiki/OpenSimLoadsheet) · [All templates](https://github.com/aorly/OpenSim-Suite/wiki/Blade) · [Original file](https://github.com/aorly/OpenSim-Suite/blob/09ed68c388e6c82c3c3037f6a655763135a50b40/modules/OpenSimLoadsheet/Resources/views/index.blade.php)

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
