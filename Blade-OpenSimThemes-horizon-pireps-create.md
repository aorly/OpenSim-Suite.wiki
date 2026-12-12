[OpenSimThemes](https://github.com/aorly/OpenSim-Suite/wiki/OpenSimThemes) · [All templates](https://github.com/aorly/OpenSim-Suite/wiki/Blade) · [Original file](https://github.com/aorly/OpenSim-Suite/blob/09ed68c388e6c82c3c3037f6a655763135a50b40/modules/OpenSimThemes/Resources/themes/horizon/pireps/create.blade.php)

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
