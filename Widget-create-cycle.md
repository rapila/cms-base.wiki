-  Process `Widget.create`
    -  Takes 2 callbacks, intermediate and finish. When passing only one, it’s the finish callback.
    -  Loads `WidgetInfo`
    -  Created instance
    -  Calls intermediate callback
    -  Calls `widget.initialize`
    -  Calls finish callback
    -  Calls `widget.prepare`
    -  Fires `prepared` on the widget
-  Process `prepareWidget`
    -  Takes 2 callbacks, intermediate and finish. When passing only one, it’s the finish callback.
    -  Calls `Widget.create`
        -  Intermediate callback is called as `Widget.create`’s finish
           callback
        -  Assigns the `widget._element`
        -  Finish callback is called as `Widget.create`’s `prepared` handler
-  Process `Widget.createWithElement`
    -  Takes 2 callbacks, intermediate and finish. When passing only one, it’s the finish callback.
    -  Calls `Widget.create`
        -  Intermediate callback is called as `Widget.create`’s
           intermediate callback
        -  Assigns `widget._element` (as the parsed Node from
           `instanceInformation.content`)
        -  Fires `element_set`
        -  Finish callback is called as `Widget.create`’s `prepared` handler
