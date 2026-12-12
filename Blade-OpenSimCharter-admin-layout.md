[OpenSimCharter](https://github.com/aorly/OpenSim-Suite/wiki/OpenSimCharter) · [All templates](https://github.com/aorly/OpenSim-Suite/wiki/Blade) · [Original file](https://github.com/aorly/OpenSim-Suite/blob/06557b0891b92470dd9e6277c46d88d22ed81e65/modules/OpenSimCharter/Resources/views/admin/layout.blade.php)

`modules/OpenSimCharter/Resources/views/admin/layout.blade.php`

View reference `opensimcharter::admin.layout`

```blade
@extends('opensimcore::admin-layout')
@section('title', 'Charter management')
@section('os_intro')Plan missions and manage aircraft and runway policies.@endsection
@section('os_actions')
<a href="{{ route('opensimcharter.index') }}">Pilot view</a>
@endsection
@section('os_body')
@include('opensimcharter::charter-manager-css')<div class="jcm"><nav class="jcm-tabs" aria-label="Charter management">@foreach(['index'=>'Missions','generate'=>'Generate','runways'=>'Runways','profiles'=>'Aircraft policies','settings'=>'Board settings','audit'=>'History'] as $key=>$label)<a href="{{ route('opensimcharter.manage.'.$key) }}" @if(request()->routeIs('opensimcharter.manage.'.$key) || ($key==='profiles' && request()->routeIs('opensimcharter.manage.profile*')) || ($key==='index' && request()->routeIs('opensimcharter.manage.create','opensimcharter.manage.edit'))) aria-current="page" @endif>{{ $label }}</a>@endforeach</nav>
@if(session('success'))<div class="jcm-notice" role="status">{{ session('success') }}</div>@endif
@if($errors->any())<div class="jcm-error" role="alert"><strong>Check these details</strong><ul>@foreach($errors->all() as $message)<li>{{ $message }}</li>@endforeach</ul></div>@endif
@yield('charter_admin')</div>@endsection
```
