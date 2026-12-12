[OpenSimThemes](https://github.com/aorly/OpenSim-Suite/wiki/OpenSimThemes) · [All templates](https://github.com/aorly/OpenSim-Suite/wiki/Blade) · [Original file](https://github.com/aorly/OpenSim-Suite/blob/29db630bfdea0b78b7a2b70b5d0fe3e964e35964/modules/OpenSimThemes/Resources/themes/horizon/pireps/create.blade.php)

`modules/OpenSimThemes/Resources/themes/horizon/pireps/create.blade.php`

View reference `Horizon / pireps.create`

```blade
@extends('app')
@section('title',__('pireps.fileflightreport'))
@section('content')
    @include('pireps.horizon-form',['editing'=>false])
@endsection
@include('pireps.scripts')
```
