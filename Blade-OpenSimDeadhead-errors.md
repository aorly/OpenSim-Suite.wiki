[OpenSimDeadhead](https://github.com/aorly/OpenSim-Suite/wiki/OpenSimDeadhead) · [All templates](https://github.com/aorly/OpenSim-Suite/wiki/Blade) · [Original file](https://github.com/aorly/OpenSim-Suite/blob/adf2bdf2441234130a3ed4df6be7a776821e9c10/modules/OpenSimDeadhead/Resources/views/errors.blade.php)

`modules/OpenSimDeadhead/Resources/views/errors.blade.php`

View reference `opensimdeadhead::errors`

```blade
@if($errors->any())<div class="jjs-errors" role="alert"><strong>Please review this request.</strong><ul>@foreach($errors->all() as $error)<li>{{ $error }}</li>@endforeach</ul></div>@endif
```
