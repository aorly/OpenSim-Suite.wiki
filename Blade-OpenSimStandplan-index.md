[OpenSimStandplan](https://github.com/aorly/OpenSim-Suite/wiki/OpenSimStandplan) · [All templates](https://github.com/aorly/OpenSim-Suite/wiki/Blade) · [Original file](https://github.com/aorly/OpenSim-Suite/blob/06557b0891b92470dd9e6277c46d88d22ed81e65/modules/OpenSimStandplan/Resources/views/index.blade.php)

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
