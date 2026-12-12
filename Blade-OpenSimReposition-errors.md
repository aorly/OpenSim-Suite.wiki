[OpenSimReposition](https://github.com/aorly/OpenSim-Suite/wiki/OpenSimReposition) · [All templates](https://github.com/aorly/OpenSim-Suite/wiki/Blade) · [Original file](https://github.com/aorly/OpenSim-Suite/blob/74a81d80eaa2e1d7a9200825c7d9ac740beea20b/modules/OpenSimReposition/Resources/views/errors.blade.php)

`modules/OpenSimReposition/Resources/views/errors.blade.php`

View reference `opensimreposition::errors`

```blade
@if($errors->any())
  <div class="jtr-notice jtr-notice--error" role="alert"><strong>Please review this request.</strong><ul>@foreach($errors->all() as $error)<li>{{ $error }}</li>@endforeach</ul></div>
@endif
```
