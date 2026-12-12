[OpenSimDeadhead](https://github.com/aorly/OpenSim-Suite/wiki/OpenSimDeadhead) · [All templates](https://github.com/aorly/OpenSim-Suite/wiki/Blade) · [Original file](https://github.com/aorly/OpenSim-Suite/blob/65645fad82c8c239de55ad8b8848fc58c5cd5828/modules/OpenSimDeadhead/Resources/views/layout.blade.php)

`modules/OpenSimDeadhead/Resources/views/layout.blade.php`

View reference `opensimdeadhead::layout`

```blade
@extends('app')
@section('css')@include('opensimdeadhead::jumpseat-css')@endsection
@section('content')<div class="jjs"><header class="jjs-heading"><div><h1>@yield('jumpseat_title','JumpSeat travel')</h1><p>Change your pilot station as a passenger. Your aircraft stays where it is.</p></div><a href="{{ route('frontend.dashboard.index') }}">Back to dashboard</a></header>@include('opensimdeadhead::errors')@yield('jumpseat')</div>@endsection
```
