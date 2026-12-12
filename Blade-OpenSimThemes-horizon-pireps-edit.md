[OpenSimThemes](https://github.com/aorly/OpenSim-Suite/wiki/OpenSimThemes) · [All templates](https://github.com/aorly/OpenSim-Suite/wiki/Blade) · [Original file](https://github.com/aorly/OpenSim-Suite/blob/de1d9725b9b53b9f276ca0e2cc85ee66ff556c63/modules/OpenSimThemes/Resources/themes/horizon/pireps/edit.blade.php)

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
