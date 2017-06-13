# DML purpose

DML (DlangUI Markup Language) is declarative language for easy describing of UI layouts (hierarchy of widgets).

Like QML, it allows to specify widget and its children, set their properties and styles.

Unlike QML, writing of event handlers in DML is not yet supported.

There is DMLEDIT example - dlangui/examples/dmledit - GUI for writing and testing DML.

DML may be used either to fill properties and populate children of existing widget, or to create new widget.

To create widget, use "WidgetClassName { ... }":

     // using DML to create new widget
     VerticalLayout layout = parseML!VerticalLayout(q{ 
         VerticalLayout { 
             TextWidget { text: "line1" } 
             TextWidget { text: "line2" } 
         } 
     });

To apply DML to existing widget, use "{ ... }":

     // using DML to fill content and set properties of specified widget
     parseML(q{ 
         { 
             backgroundColor: "#FFFFFF"
             TextWidget { text: "line1" } 
             TextWidget { text: "line2" } 
         } 
     }, this);


# DML syntax

DML syntax is similar to JSON or QML.

Comments:

    // one line comment till end of line
    /* Multiline comment
       may span several lines */

Identifiers must start with alpha or underscore, may content alpha, digits, and underscores (case sensitive):

    SomeIdent
    MY_IDENT
    _ident123

Blocks are delimited with `{}`

`DMLFile`: 
* `WidgetDefinitionBlock`
* `WidgetDefinitionBlockNoType`

`WidgetDefinitionBlock`

* `WidgetType` *{* `BlockContent` *}*

`WidgetDefinitionBlockNoType`

* *{* `BlockContent` *}*

`WidgetType`:

* `Identifier`

`BlockContent`:

* *empty*
* `WidgetDefinitionBlock` `BlockContent`
* `PropertyDefinitions` `BlockContent`

`PropertyDefinitions`:

* `PropertyDefinition`
* `PropertyDefinition` *;* `PropertyDefinitions`
* `PropertyDefinitions` *newline* `PropertyDefinitions`

`PropertyDefinition`:

* `Identifier` *:* `PropertyValue`

Identifiers are case sensitive.

When identifier string is expected, and identifier starts with alpha, and contains only alphas, digits and underscores, quotation marks may be omitted.

TBD

## Standard registered widget types

| type | module | description |
| ---- | ------ | ----------- |
| Widget | dlangui.widgets.widget | base widget class (cannot contain children) |
| TextWidget | dlangui.widgets.controls | static text |

...

TBD

## Standard widget properties

TBD

# Registering widgets for using in DML

TBD

# Registering custom widget properties

Widgets inherit DML attributes of parent widget class.

You may want to add custom attributes to your widget class.

TBD
