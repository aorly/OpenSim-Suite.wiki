[OpenSimThemes](https://github.com/aorly/OpenSim-Suite/wiki/OpenSimThemes) · [All templates](https://github.com/aorly/OpenSim-Suite/wiki/Blade) · [Original file](https://github.com/aorly/OpenSim-Suite/blob/06557b0891b92470dd9e6277c46d88d22ed81e65/modules/OpenSimThemes/Resources/themes/horizon/pireps/create.blade.php)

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
