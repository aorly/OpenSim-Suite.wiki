[OpenSimThemes](https://github.com/aorly/OpenSim-Suite/wiki/OpenSimThemes) · [All templates](https://github.com/aorly/OpenSim-Suite/wiki/Blade) · [Original file](https://github.com/aorly/OpenSim-Suite/blob/06557b0891b92470dd9e6277c46d88d22ed81e65/modules/OpenSimThemes/Resources/themes/horizon/pireps/edit.blade.php)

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
