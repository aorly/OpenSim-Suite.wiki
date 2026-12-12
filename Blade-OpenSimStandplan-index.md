[OpenSimStandplan](https://github.com/aorly/OpenSim-Suite/wiki/OpenSimStandplan) · [All templates](https://github.com/aorly/OpenSim-Suite/wiki/Blade) · [Original file](https://github.com/aorly/OpenSim-Suite/blob/1095fc4c2d992ab6cf552878981c12244bac72b7/modules/OpenSimStandplan/Resources/views/index.blade.php)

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
