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

Blocks are delimited with `{}`

DML file: *Widget definition block* or *Widget definition block w/o type*

*Widget definition block*:

     WidgetType   {     block content definitions    }

*WidgetType*:

     identifier

*Widget definition block w/o type*:

     {     block content definitions    }

*block content definitions*:

     empty
     Widget definition block      block content definitions
     Property definition          block content definitions


Identifiers are case sensitive.

When identifier string is expected, and identifier starts with alpha, and contains only alphas, digits and underscores, quotation marks may be omitted.

TBD

## Standard registered widget types

| type | module | description |
| ---- | ------ | ----------- |
| Widget | dlangui.widgets.widget | base widget class (cannot contain children) |
| TextWidget | dlangui.widgets.controls | static text |

TBD

## Standard widget properties

TBD

# Registering widgets for using in DML

TBD

# Registering custom widget properties

Widgets inherit DML attributes of parent widget class.

You may want to add custom attributes to your widget class.

TBD
