[OpenSimDeadhead](https://github.com/aorly/OpenSim-Suite/wiki/OpenSimDeadhead) · [All templates](https://github.com/aorly/OpenSim-Suite/wiki/Blade) · [Original file](https://github.com/aorly/OpenSim-Suite/blob/de1d9725b9b53b9f276ca0e2cc85ee66ff556c63/modules/OpenSimDeadhead/Resources/views/errors.blade.php)

`modules/OpenSimDeadhead/Resources/views/errors.blade.php`

View reference `opensimdeadhead::errors`

```blade
@if($errors->any())<div class="jjs-errors" role="alert"><strong>Please review this request.</strong><ul>@foreach($errors->all() as $error)<li>{{ $error }}</li>@endforeach</ul></div>@endif
```
