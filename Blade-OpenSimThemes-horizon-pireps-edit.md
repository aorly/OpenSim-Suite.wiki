[OpenSimThemes](https://github.com/aorly/OpenSim-Suite/wiki/OpenSimThemes) · [All templates](https://github.com/aorly/OpenSim-Suite/wiki/Blade) · [Original file](https://github.com/aorly/OpenSim-Suite/blob/09ed68c388e6c82c3c3037f6a655763135a50b40/modules/OpenSimThemes/Resources/themes/horizon/pireps/edit.blade.php)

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
