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

## <theme> element

`<theme>` is a main element of theme file. It's main attributes: `id` is theme id, must correspond to resource file name. `parent` is optional attribute, referencing to parent theme. 
If parent theme is specified, it will be loaded (included) before loading of this theme content. This behavior allows to override only a part of standard theme.
 
More attributes may be specified in `<theme>` element, e.g. default font size and face.

`<theme>` element may contain `<style>`, `<state>`, `<drawable>`, and `<color>` child elements.

`theme` and `style` elements are similar. `theme` is just a special case of `style`.

Difference:
* Attribute values specified in theme are used as fallback values, if not specified in style.
* `parent` attribute of `style` refers to base style, to use as fallback for attributes not specified in this element.
* `parent` attribute of `theme` refers to parent theme resource, not to parent style.
* `theme` may contain `style` elements, but `style` cannot contain nested `style` elements.

Following section is applicable to `theme` element as well.

## `style` element

Style is a set of properties describing look&feel of widgets or widget parts.

Sample style with id STATIC_TEXT which uses TEXT style as base, and changes margins, padding, alignment and text color.

    <style id="STATIC_TEXT"
        parent="TEXT"
        margins="0,0,1,0"
        padding="1,0,1,0"
        align="Left|VCenter"
        textColor="#FF0000"
        >
    </style>

`id` mandatory attribute defines unique id of style. Used by application to assign this style to some widgets.

    widget.styleId = "STATIC_TEXT";

`parent` attribute refers to parent style id. Parent style is used for getting properties which are not specified in this style.

Parent styles must be defined before child styles.

`theme` acts as a parent for all styles which don't have `parent` attribute specified.


### `style` attributes

| *name* | *type*     | *description* | *example* |
| ------ | ---------- | ------------- | --------- |
| id     | id string  | unique id for style | `id="MY_STYLE"` |
| parent | id string  | id of parent style to use as a fallback for properties not specified in current style | `parent="BUTTON"` |
| backgroundImageId | drawable resource id | id drawable resource to draw as widget background (includes padding, excludes margins) | `backgroundImageId="button_bg_blue"` |
| backgroundColor | color | color to draw as widget background (includes padding, excludes margins) | `backgroundColor="#FF00FF"` |
| textColor | color | color to draw text in widget | `textColor="#FF00FF"` |
| margins | dimensions | margins from widget box to parent box (widget background is excluded from margins) | `margins="10px,5pt,3,3"` |
| padding | dimensions | padding widget box to content (widget background will include padding) | `padding="3,4,1em,1.5em"` |
| minWidth | dimension | minimal width of widget | `minWidth="300px"` |
| maxWidth | dimension | maximal width of widget | `maxWidth="300pt"` |
| minHeight | dimension | minimal height of widget | `minHeight="3em"` |
| maxHeight | dimension | maximal height of widget | `maxHeight="100"` |
| maxLines | integer | maximal number of text lines; applicable to some types of widgets | `maxLines="3"` |
| fontFace | font face | list of font face to use for displaying text | `fontFace="Arial;DjVu Sans"` |
| fontFamily | font family | list of font face to use for displaying text | `fontFamily="monospace"` |
| fontSize | dimension | size of font for displaying text in widget | `fontSize="12pt"` |
| fontWeight | font weight | weight of font | `fontWeight="bold"` |
| layoutWidth | layout dimension | FILL_PARENT, WRAP_CONTENT or fixed dimension | `layoutWidth="fill"` |
| layoutHeight | layout dimension | FILL_PARENT, WRAP_CONTENT or fixed dimension | `layoutHeight="wrap"` |
| alpha | dimension | widget transparency (0==opaque, 100%==transparent) | `alpha="50%"` |
| textFlags | text flags | text property flags - set of HotKeys, UnderlineHotKeys, UnderlineHotKeysWhenAltPressed, Underline | `textFlags="Underline"` |
| focusRectColors | focus rect colors | defines focus rectangle properties | `focusRectColors="#000"` |

### Style attribute types

#### id string

Unique id for style; string starting with a..z, may contain digits, hyphens and underscores.

Example: "my_style1"

#### dimension

Number with optional type suffix (similar to CSS)

| sample value | description |
| ------------ | ----------- |
| 123px | 123 pixels |
| 123 | integer 123 (usually same as px) |
| 123pt | 12 points (scaled for different DPI) |
| 1.5em | 1.5 of line height (scaled based on font size) |
| 10% | 10 % of base dimension |

#### dimensions

Comma separated list of 4 dimensions. E.g. "1,2,3,4"

#### drawable resource id

| sample value | description |
| ------------ | ----------- |
| button_background | Drawable resource id, e.g. may correspond to file "button_background.9.png" |
| win_background.tiled | Drawable resource id, e.g. may correspond to file "win_background.png" which will be drawn TILED  |
| #123 | solid color RGB value |
| #112233 | solid color RRGGBB value |
| @null | No drawable (transparent) |
| {......} | Special inline drawable definition for Console mode |


#### color

| sample value | description |
| ------------ | ----------- |
| #123 | RGB value |
| #112233 | RRGGBB value |
| red | standard color name |


### `style` child elements

* `state` - override some properties for different states
* `color` - define or override named color
* `drawable` - define or override named drawable (e.g. image or color)
* `length` - define or override named dimension value (custom numeric property)

## `state` element

`State` element redefines part of parent style properties for particular combination of widget state flags.

## `color` element

As a child of `theme`, `style` or `state` elements, `color` element defines or overrides custom named color value.


## `drawable` element

As a child of `theme`, `style` or `state` elements, `drawable` element defines or overrides custom named drawable resource.

## `length` element

As a child of `theme`, `style` or `state` elements, `length` element defines or overrides custom named numeric or dimension value.


