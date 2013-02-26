## Process Widget.create

 -  Takes 2 callbacks: intermediate and finish. When passing only one, it’s the finish callback.
 -  Loads `WidgetInfo`
 -  Created instance
 -  Calls intermediate callback
 -  Calls `widget.initialize`
 -  Calls finish callback
 -  Calls `widget.prepare`
 -  Fires `prepared` on the widget

## Process Widget.createOnce (as of rapila 1.1)

 - Takes 3 callbacks: apply, finish and intermediate
 - Takes a context which can be an object or an array of `[object, string]`
   - If none is given, the widget instance is stored in `<WidgetPrototype>.__createOnceInstance`.
   - Otherwise it is stored in the property context[1] of the object context[0].
   - `context` is set to `[object, '__createOnceInstance']` if it’s an object
 - If an instance exists
   - The apply callback is executed with the instance passed as the only argument.
 - Otherwise
   - Widget.create is called with the given intermediate and finish callbacks.
   - The instance is stored in the location indicated by `context` only after the finish callback is executed.
   - The apply callback is executed

## Process $(…).prepareWidget

 -  Takes 2 callbacks, intermediate and finish. When passing only one, it’s the finish callback.
 -  Calls `Widget.create`
     -  Intermediate callback is called as `Widget.create`’s finish callback
     -  Assigns the `widget._element`
     -  Finish callback is called as `Widget.create`’s `prepared` handler

## Process Widget.createWithElement

 -  Takes 2 callbacks, intermediate and finish. When passing only one, it’s the finish callback.
 -  Calls `Widget.create`

 -  Intermediate callback is called as `Widget.create`’s intermediate callback
     -  Assigns `widget._element` (as the parsed Node from `instanceInformation.content`)
     -  Fires `element_set`, passing the element
     -  Finish callback is called as `Widget.create`’s `prepared` handler
