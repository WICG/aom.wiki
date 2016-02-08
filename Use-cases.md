## Use case: Create virtual accessibility trees

Some authors create web interfaces using an HTML Canvas or some other direct-drawing API to render an interface instead of using native HTML elements. Currently the only way to make this type of solution accessible is by creating hidden DOM elements for accessibility, either as part of the Canvas fallback content, or just with DOM elements placed behind the visual UI in the Z-order. This is an ugly hack and it's wasteful, as there's a lot of overhead to adding DOM elements to the page - it impacts layout, style resolution, etc.

Instead, it should be possible to create virtual accessibility objects for a portion of a page's accessibility tree.

## Use case: Override accessible focus and selection

If a web author is going to be able to create virtual accessible objects that don't correspond to DOM elements, that implies that the author needs to be in control of what accessible element is focused, and where the text selection is.

Note that it isn't sufficient for there to simply be an accessible focus event. AT needs to be able to query what object has focus at any time. A web author should be able to return any accessible object on the page, which may not correspond to the document.activeElement. Same with selection - if text is selected inside a canvas-based text editor, the author should be able to implement functions that return the selection start and end in the accessibility tree, and other information about the selection, like its bounding box, line breaks, etc.

## Use case: Events from accessibility clients

One of the major gaps in ARIA is that a custom control can't be manipulated via accessibility actions.

For example, on almost all platforms, a native HTML slider <input type=range value=5 min=1 max=10> can be modified by AT, typically some sort of setValue action. The browser receives the setValue on the accessible element and modifies the HTML control directly.

An ARIA slider doesn't work that way:

<div role="slider" aria-valuenow=5 aria-valuemin=1 aria-valuemax=10></div>

If AT or an automation client tries to call setValue on this object, nothing happens.

A scripting API for web accessibility could address this gap, allowing the web author to respond to these actions directly.

## Use case: replace IDREF in ARIA

Some ARIA attributes express relationships between DOM elements via an IDREF, where one element specifies the ID of the other. Two examples are aria-labelledby, and aria-activedescendant.

There are two drawbacks to this:

1. It can be cumbersome to add an ID to every element that needs to be referenced, for example adding an ID to every item in a dynamic list box so that the active descendant can be updated as the selected item in the list changes.

2. There are times when it's desirable to express a relationship between two elements that are within the same origin, but not the same ID namespace. For example, it's not possible in ARIA to express a relationship between two elements in different frames (even from the same origin), or between an element in the main page and an element inside a web component's shadow DOM.

Making it possible to implement accessibility support on the web via scripting would address this problem. Instead of setting an element's aria-activedescendant attribute to the ID of another element, it would be possible to directly establish the descendant relationship between one Element object and another Element object.

## Use case: explore accessibility API for existing document

Existing web accessibility APIs are complicated and it isn't always obvious to web authors how declarative accessibility markup affects the actual accessibility properties exposed to clients via native accessibility APIs.

One use of a scripting web accessibility API would be for a web author to explore the resulting accessibility tree for an existing web page and the properties of those objects.
