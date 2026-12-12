[OpenSimDeadhead](https://github.com/aorly/OpenSim-Suite/wiki/OpenSimDeadhead) · [All templates](https://github.com/aorly/OpenSim-Suite/wiki/Blade) · [Original file](https://github.com/aorly/OpenSim-Suite/blob/74a81d80eaa2e1d7a9200825c7d9ac740beea20b/modules/OpenSimDeadhead/Resources/views/layout.blade.php)

`modules/OpenSimDeadhead/Resources/views/layout.blade.php`

View reference `opensimdeadhead::layout`

```blade
@extends('app')
@section('css')@include('opensimdeadhead::jumpseat-css')@endsection
@section('content')<div class="jjs"><header class="jjs-heading"><div><h1>@yield('jumpseat_title','JumpSeat travel')</h1><p>Change your pilot station as a passenger. Your aircraft stays where it is.</p></div><a href="{{ route('frontend.dashboard.index') }}">Back to dashboard</a></header>@include('opensimdeadhead::errors')@yield('jumpseat')</div>@endsection
```
