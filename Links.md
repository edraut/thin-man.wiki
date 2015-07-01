## Example
```HTML+ERB
<%= ajax_link 'edit', edit_user_path(user), {}, dom_target(user) %>
```
## `ajax_link` is similar to Rails `link_to` with extra parameters
The first three arguments are the same as rails `link_to` helper: link text, link href, and an html options hash. 

The fourth argument is a css selector telling thin man where to place the response html.

The remaining arguments are optional named parameters, described below

## All the Options
`insert_method` is a jquery placement method, e.g. 'append', 'before', etc. The default is 'html', replacing the contents of the target with the response html.

`http_method` tells thin_man what kind of http request to make to the server, e.g. GET, POST, PATCH, etc. The default for links is GET

## Full Example
```HTML+ERB
<%= ajax_link 'add one', things_path, {}, '#things_container', http_method: 'POST', insert_method: 'append' %>
```
This example will send an http POST request to the increment_counter path. The response will be appended to the dom element with the id 'things_container'. The http_method and insert_method options are independent, this example just uses both for brevity.


