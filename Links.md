## Example
```HTML+ERB
<%= ajax_link 'edit', edit_user_path(user), {}, dom_target(user) %>
```
## ajax_link - Rails link_to plus AJAX parameters
The first three arguments are the same as rails `link_to` helper: link text, link href, and an html options hash. 

The fourth argument is a css selector telling thin man where to place the response html.

The remaining arguments are optional named parameters, described below

## All the Options
`insert_method` is a jquery placement method, e.g. `append`, `before`, etc. The default is `html`, replacing the contents of the target with the response html.

`http_method` tells thin_man what kind of http request to make to the server, e.g. GET, POST, PATCH, etc. The default for links is GET

`empty_on_success` tells thin_man to empty the dom element indicated by the given selector after a successful response.

`remove_on_success` tells thin_man to remove the dom element indicated by the given selector after a successful response.

`progress_target` tells thin_man where to display the progress indicator. Defaults to the response target.

`mask_target` tells thin_man where to display a mask blocking interaction while awaiting a response.

`mask_message` tells thin_man what text to display over the mask while waiting.

`scroll_to` tells thin_man to gracefully scroll to the top of the target after a successful response.

`no_mouse_click` this is a boolean which would default to false. It renders the the link un-clickable in the browser. More often this is relevant with instant links so stop a user from accidentally clicking a ajax_link_now, which can have extremely unpredictable behavior. However it can have its uses in a normal ajax link case where, perhaps upon reloading a partial, the preference would be to disable clicking.

## Full Example
```HTML+ERB
<%= ajax_link 'add one', things_path, {}, '#things_container',
  http_method: 'POST', insert_method: 'append',
  empty_on_success: '#new_thing_form_container',
  progress_target: '#spinner_container',
  mask_target: '#new_thing_form_container',
  mask_message: "We're creating your thing...",
  no_mouse_click: false,
  scroll_to: true
 %>
```
This example will send an http POST request to the things_path. While the request is being sent, the progress indicator will be displayed in the element with the DOM id 'spinner_container'. A mask will be placed over the element with the id `new_thing_form_container` displaying the text "We're creating your thing...". The response will be appended to the dom element with the id `things_container` and scroll to the top of the target. Upon a successful response from the server, thin_man will empty the contents of the dom element with the id `new_thing_form_container`.

## Example with a plain DOM element
```HTML+ERB
<div href="http://my_url.com" <%= ajax_link_attrs dom_target(user) %>>
  ... some complex HTML here ...
</div>
```
## ajax_link_attrs
This takes the same params as ajax_link (except for the link_to params like link text and href), but will generate plain strings for data-attributes on any element. Thin_man will then make that whole element a clickable ajax link.

