[OpenSimCharter](https://github.com/aorly/OpenSim-Suite/wiki/OpenSimCharter) · [All templates](https://github.com/aorly/OpenSim-Suite/wiki/Blade) · [Original file](https://github.com/aorly/OpenSim-Suite/blob/74a81d80eaa2e1d7a9200825c7d9ac740beea20b/modules/OpenSimCharter/Resources/views/admin/layout.blade.php)

`modules/OpenSimCharter/Resources/views/admin/layout.blade.php`

View reference `opensimcharter::admin.layout`

```blade
@extends('admin.app')
@section('title','Charter management')
@section('content')@include('opensimcharter::charter-manager-css')<div class="jcm"><header class="jcm-header"><div><h1>Charter management</h1><p>Manage missions and the aircraft policies that keep them flyable.</p></div><a href="{{ route('opensimcharter.index') }}">View pilot board →</a></header><nav class="jcm-tabs" aria-label="Charter management">@foreach(['index'=>'Missions','generate'=>'Generate','runways'=>'Runways','profiles'=>'Aircraft policies','settings'=>'Board settings','audit'=>'History'] as $key=>$label)<a href="{{ route('opensimcharter.manage.'.$key) }}" @if(request()->routeIs('opensimcharter.manage.'.$key) || ($key==='profiles' && request()->routeIs('opensimcharter.manage.profile*')) || ($key==='index' && request()->routeIs('opensimcharter.manage.create','opensimcharter.manage.edit'))) aria-current="page" @endif>{{ $label }}</a>@endforeach</nav>
@if(session('success'))<div class="jcm-notice" role="status">{{ session('success') }}</div>@endif
@if($errors->any())<div class="jcm-error" role="alert"><strong>Check these details</strong><ul>@foreach($errors->all() as $message)<li>{{ $message }}</li>@endforeach</ul></div>@endif
@yield('charter_admin')</div>@endsection
```
