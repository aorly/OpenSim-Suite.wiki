[OpenSimAcademy](https://github.com/aorly/OpenSim-Suite/wiki/OpenSimAcademy) · [All templates](https://github.com/aorly/OpenSim-Suite/wiki/Blade) · [Original file](https://github.com/aorly/OpenSim-Suite/blob/b382347f2c3e76e86303c3c7bbe8a3c7bdf8f788/modules/OpenSimAcademy/Resources/views/certificate.blade.php)

`modules/OpenSimAcademy/Resources/views/certificate.blade.php`

View reference `TypeRatingExams::certificate`

```blade
@extends('app')
@section('title', 'Training certificate')
@section('content')
<h1>Training certificate</h1><p>{{ config('app.name') }} · Virtual airline training only</p><section class="card"><div class="card-body"><h2>{{ $exam->title }}</h2><p>{{ $user->name_private }} passed with {{ $attempt->percentage }}%.</p><p>{{ $attempt->getCertificateCode() }}</p><p>This is a simulation qualification, not a real-world aviation licence.</p></div></section>
@endsection
```
