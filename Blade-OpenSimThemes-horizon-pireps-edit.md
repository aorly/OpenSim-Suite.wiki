[OpenSimThemes](https://github.com/aorly/OpenSim-Suite/wiki/OpenSimThemes) · [All templates](https://github.com/aorly/OpenSim-Suite/wiki/Blade) · [Original file](https://github.com/aorly/OpenSim-Suite/blob/29db630bfdea0b78b7a2b70b5d0fe3e964e35964/modules/OpenSimThemes/Resources/themes/horizon/pireps/edit.blade.php)

`modules/OpenSimThemes/Resources/themes/horizon/pireps/edit.blade.php`

View reference `Horizon / pireps.edit`

```blade
@extends('app')
@section('title',__('pireps.editflightreport'))
@section('content')
    @include('pireps.horizon-form',['editing'=>true])
@endsection
@include('pireps.scripts')
```
