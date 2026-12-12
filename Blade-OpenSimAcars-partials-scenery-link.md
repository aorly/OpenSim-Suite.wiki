[OpenSimAcars](https://github.com/aorly/OpenSim-Suite/wiki/OpenSimAcars) · [All templates](https://github.com/aorly/OpenSim-Suite/wiki/Blade) · [Original file](https://github.com/aorly/OpenSim-Suite/blob/725fc1ee15fc9396c6cbfc43a82020ca07e36290/modules/OpenSimAcars/Resources/views/partials/scenery-link.blade.php)

`modules/OpenSimAcars/Resources/views/partials/scenery-link.blade.php`

View reference `opensimacars::partials.scenery-link`

```blade
{{-- Example: include on a signed-in pilot's OWN profile, passing profileUser. --}}
@auth
    @if(isset($profileUser) && (string) $profileUser->id === (string) auth()->id() && \Illuminate\Support\Facades\Route::has('opensimacars.profile.scenery'))
        <a href="{{ route('opensimacars.profile.scenery') }}" class="btn btn-secondary">My scenery</a>
    @endif
@endauth
```
