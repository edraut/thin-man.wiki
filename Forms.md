## Example
```HTML+ERB
<%= form_for user, html: ajax_form_hash(dom_target(user)) do |f| %>
  ...
<% end %>
```
## ajax_form_hash adds ajax options to a form
The first argument is a css selector telling thin man where to place the response html.

The remaining arguments are optional named parameters, described below.

This method returns a hash of data-attributes for use in a rails helper.

## All the Options
`insert_method` is a jquery placement method, e.g. `append`, `before`, etc. The default is `html`, replacing the contents of the target with the response html. This option behaves the same as the insert_method option in ajax_link. This only applies to successful responses (HTTP 200).

`error_target` is a css selector telling thin man where to put the response if the http response code is not 200 OK.

`empty_on_success` is a css selector telling thin man to empty the contents of the selected dom element upon a successful response from the server.

`remove_on_success` is a css selector telling thin man to remove the contents of the selected dom element upon a successful response from the server.

`reset_on_success` - if present this option tells thin_man to reset the form after a successful response.

`mask_target` tells thin_man where to display a mask blocking interaction while awaiting a response.

`mask_message` tells thin_man what text to display over the mask while waiting.

## Full Example
```HTML+ERB
<%= form_for User.new,
      html: ajax_form_hash('#users_container',
        insert_method: 'append',
        error_target: '#new_user_form_container',
        reset_on_success: true,
        mask_target: '#id_of_this_form',
        mask_message: "We're creating your user...") do |f| %>
  ...
<% end %>
```

This form will append successful response html to the dom element with the id `users_container`. Upon a successful response, the will be reset. However, if the response is an error, the html result will be inserted into the dom element with the id `new_user_form_container`, presumably a new rendering of the form with errors displayed. 