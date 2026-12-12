[OpenSimDeadhead](https://github.com/aorly/OpenSim-Suite/wiki/OpenSimDeadhead) · [All templates](https://github.com/aorly/OpenSim-Suite/wiki/Blade) · [Original file](https://github.com/aorly/OpenSim-Suite/blob/738176b928326bf9d30ce29eb96330e75ddf9e2b/modules/OpenSimDeadhead/Resources/views/errors.blade.php)

`modules/OpenSimDeadhead/Resources/views/errors.blade.php`

View reference `opensimdeadhead::errors`

```blade
@if($errors->any())<div class="jjs-errors" role="alert"><strong>Please review this request.</strong><ul>@foreach($errors->all() as $error)<li>{{ $error }}</li>@endforeach</ul></div>@endif
```
