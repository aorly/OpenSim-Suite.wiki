[OpenSimDeadhead](https://github.com/aorly/OpenSim-Suite/wiki/OpenSimDeadhead) · [All templates](https://github.com/aorly/OpenSim-Suite/wiki/Blade) · [Original file](https://github.com/aorly/OpenSim-Suite/blob/2d49d896912739865e77134cc647060087a993ed/modules/OpenSimDeadhead/Resources/views/errors.blade.php)

`modules/OpenSimDeadhead/Resources/views/errors.blade.php`

View reference `opensimdeadhead::errors`

```blade
@if($errors->any())<div class="jjs-errors" role="alert"><strong>Please review this request.</strong><ul>@foreach($errors->all() as $error)<li>{{ $error }}</li>@endforeach</ul></div>@endif
```
