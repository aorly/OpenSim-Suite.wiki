[OpenSimStandplan](https://github.com/aorly/OpenSim-Suite/wiki/OpenSimStandplan) · [All templates](https://github.com/aorly/OpenSim-Suite/wiki/Blade) · [Original file](https://github.com/aorly/OpenSim-Suite/blob/b382347f2c3e76e86303c3c7bbe8a3c7bdf8f788/modules/OpenSimStandplan/Resources/views/index.blade.php)

`modules/OpenSimStandplan/Resources/views/index.blade.php`

View reference `opensimstandplan::index`

```blade
@extends('app')
@section('content')
<div class="container">
<h2>Gate assignments</h2>
@if(session('message'))<p role="status">{{ session('message') }}</p>@endif
@foreach($errors->all() as $error)<p role="alert">{{ $error }}</p>@endforeach
@include('opensimstandplan::planner')
</div>
@endsection
```
