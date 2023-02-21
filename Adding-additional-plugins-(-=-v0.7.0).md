Credit to [@jeffcaulfield-morphsites](https://github.com/waynestate/nova-ckeditor4-field/issues/14#issuecomment-493035171)

The information below details adding additional plugins to the CKEditor that is not within the core plugins for the full. Replace `ckeditor-codemirror-plugin` with which ever plugin you wish to use.

1. Add the plugin source via `yarn add ckeditor-codemirror-plugin` or similar.
1. Add something like the following to webpack.mix.js (or equivalent) to copy the needed files to the `js/vendor` public folder.
    ```js
    mix.copyDirectory('node_modules/ckeditor-codemirror-plugin/codemirror', 'public/js/vendor/codemirror')
    ```

1. Create ckeditor.js in `public/vendor/nova` with content like the following (adapt to suit your needs).
    ```js
    (function () {
        if (CKEDITOR) {
    
            // enable external plugins here
            CKEDITOR.plugins.addExternal('codemirror', '/js/vendor/codemirror/');
    
            // adjust CKEditor behaviour to prevent mangling of complex markup
            CKEDITOR.on('instanceReady', function(ev) {
    
                var writer = ev.editor.dataProcessor.writer;
    
                writer.indentationChars = '\t';
    
                writer.setRules('p', {
                    indent: true,
                    breakBeforeOpen: true,
                    breakAfterOpen: false,
                    breakBeforeClose: false,
                    breakAfterClose: true
                });
    
                writer.setRules('div', {
                    indent: true,
                    breakBeforeOpen: true,
                    breakAfterOpen: true,
                    breakBeforeClose: true,
                    breakAfterClose: true
                });
    
            });
    
            CKEDITOR.dtd.$removeEmpty['i'] = false;
            CKEDITOR.dtd.a.div = true;
            CKEDITOR.dtd.a.p = true;
    
            CKEDITOR.config.autoParagraph = false;
    
        }
    })();
    ```
1. In your `NovaServiceProvider::boot` method, inject the above script after the call to `parent::boot()` such that the nova-ckeditor script loads before this one.
    ```php
    public function boot()
    {
        parent::boot();
        
        // this must occur AFTER parent::boot()
        Nova::serving(function (ServingNova $event) {
            Nova::script('ckeditor-codemirror-plugin', __DIR__ . '/../../public/vendor/nova/ckeditor.js');
        });
    }
    ```
1. Finally, enable the plugin in `config/nova/ckeditor-field.php`.
    ```php
    <?php
    return [
    
        'options' => [
    
            // ...
    
            'extraPlugins' => 'codemirror',
    
            // ...
    
        ],
    
        // ...
    
    ];
    ```