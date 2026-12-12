[OpenSimAcademy](https://github.com/aorly/OpenSim-Suite/wiki/OpenSimAcademy) · [All templates](https://github.com/aorly/OpenSim-Suite/wiki/Blade) · [Original file](https://github.com/aorly/OpenSim-Suite/blob/738176b928326bf9d30ce29eb96330e75ddf9e2b/modules/OpenSimAcademy/Resources/views/certificate.blade.php)

`modules/OpenSimAcademy/Resources/views/certificate.blade.php`

View reference `TypeRatingExams::certificate`

```blade
@extends('app')
@section('title', 'Training certificate')
@section('content')
<h1>Training certificate</h1><p>{{ config('app.name') }} · Virtual airline training only</p><section class="card"><div class="card-body"><h2>{{ $exam->title }}</h2><p>{{ $user->name_private }} passed with {{ $attempt->percentage }}%.</p><p>{{ $attempt->getCertificateCode() }}</p><p>This is a simulation qualification, not a real-world aviation licence.</p></div></section>
@endsection
```
