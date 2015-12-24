## Default Progress Indicator

## CSRF token

## Flash Messages

```HTML+erb
<div class="my-flash" style="display: none;" data-thin-man-flash-template>
  <a class="my-dismiss" data-dismiss="alert">&#215;</a>
  <div data-thin-man-flash-content></div>
</div>
```

In order to get flash messages from Thin Man you need to add some html to your layout with the thin_man data attributes.

`data-thin-man-flash-template` This element will be cloned and displayed whenever there is a flash message. Style it however you like, just be aware that the clone will be absolutely positioned at runtime. It may have any contents you choose, including your own custom dismiss control.

__Custom Dismiss Control__
In the example above, the app defines its own dismiss style and behavior using the `my-dismiss` class and the `data-dismiss` binder. These are examples only, you must define your own dismiss control that fits the look and feel of your project.

`data-thin-man-flash-content` This element will contain the actual flash message content from the AJAX response. See [[Responder|Responder]] for details on how to create a flash response.