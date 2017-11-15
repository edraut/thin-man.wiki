## Default Progress Indicator

```HTML+erb
<div class="ajax-progress" style="display: none;" id="ajax_progress_container">
  <%= image_tag 'ajax-loader.gif' %>
</div>
```

In order for Thin Man to show a default progress indicator for AJAX requests awaiting a response, you must provide the template in your layout. It must have the DOM id 'ajax_progress_container'. In the example above, the parent project has defined an `ajax-progress` class and provides an image asset `ajax-loader.gif`. These are examples only, you must style the progress indicator and provide visual content asset that fits your project's look-and-feel.

## CSRF token

```HTML+erb
<meta name="csrf-token" content="<%= form_authenticity_token.to_s %>">
```

In order for Thin Man to send POST and PATCH requests with the correct CSRF token for Rails controllers, you must add the Rails `form_authenticity_token` to your layout in an meta tag that has the name attribute `csrf-token` and the content set to the token value.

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

`data-thin-man-flash-content` This element will contain the actual flash message content from the AJAX response. See [[Responses|Responses#flash-messages]] for details on how to create a flash response.

## Masking Content While Awaiting a Response
If you want to use the `mask_target` and `mask_message` options for links or forms, you'll need to provide thin_man with a template for the dom of said mask. Don't forget to style it, thin_man is for those who need to build their own look-and-feel!

```HTML+erb
<div class="ajax-mask-public" style="display: none;" id="thin_man_mask">
  <div class="ajax-mask-message" data-thin-man-mask-message="true"></div>
</div>
```