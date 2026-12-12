[OpenSimStandplan](https://github.com/aorly/OpenSim-Suite/wiki/OpenSimStandplan) · [All templates](https://github.com/aorly/OpenSim-Suite/wiki/Blade) · [Original file](https://github.com/aorly/OpenSim-Suite/blob/adf2bdf2441234130a3ed4df6be7a776821e9c10/modules/OpenSimStandplan/Resources/views/index.blade.php)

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
