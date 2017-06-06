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

