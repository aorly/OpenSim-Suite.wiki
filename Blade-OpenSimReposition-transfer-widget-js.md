[OpenSimReposition](https://github.com/aorly/OpenSim-Suite/wiki/OpenSimReposition) · [All templates](https://github.com/aorly/OpenSim-Suite/wiki/Blade) · [Original file](https://github.com/aorly/OpenSim-Suite/blob/06557b0891b92470dd9e6277c46d88d22ed81e65/modules/OpenSimReposition/Resources/views/transfer-widget-js.blade.php)

`modules/OpenSimReposition/Resources/views/transfer-widget-js.blade.php`

View reference `opensimreposition::transfer-widget-js`

```blade
<script>
(function () {
    'use strict';
    function initialize() {
        var $ = window.jQuery;
        if (!$ || !$.fn.select2) return;
        $('[data-jtr-select]').each(function () {
            var $select = $(this);
            if ($select.hasClass('select2-hidden-accessible')) return;
            $select.select2({
                width: '100%',
                placeholder: 'Search tail, aircraft type or airport',
                allowClear: true,
                minimumResultsForSearch: 0,
                dropdownParent: $select.closest('.jtr-widget')
            });
            var label = this.getAttribute('aria-labelledby');
            if (label) $select.next('.select2-container').find('.select2-selection').attr('aria-labelledby', label);
            $select.on('select2:open', function () {
                var input = $select.closest('.jtr-widget').find('.select2-search__field');
                input.attr('aria-label', 'Search aircraft by tail, type or airport');
                if (input.length) input[0].focus();
            });
        });
    }
    if (document.readyState === 'loading') document.addEventListener('DOMContentLoaded', initialize, { once: true });
    else initialize();
}());

</script>
```
