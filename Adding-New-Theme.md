# Adding new theme to DlangUI application

Read following tutorials before this one:

* [Adding Resources](Adding-Resources)

## Theme file

Theme is an .xml resource file of special structure. It's a bit similar to theme files in Android.

Theme ID is name of resource file w/o .xml suffix.

It's a good practice to use `theme_` prefix in theme resource files.

Template for custom theme file - resource file theme_my_cool.xml:

    <?xml version="1.0" encoding="utf-8"?>
    <theme 
         id="theme_my_cool"
         parent="theme_default">
    
    </theme>

`<theme>` is a main element of theme file. It's main attributes: `id` is theme id, must correspond to resource file name. `parent` is optional attribute, referencing to parent theme. 
If parent theme is specified, it will be loaded (included) before loading of this theme content. This behavior allows to override only a part of standard theme.
 
More attributes may be specified in `<theme>` element, e.g. default font size and face.

