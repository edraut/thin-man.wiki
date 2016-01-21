Delete links offer deletion of resources via ajax.

## Example

```HTML+erb
<%= ajax_delete 'delete', user_path(user), {}, dom_target(user) %>
```

## ajax_delete - Rails link_to plus AJAX delete options

The first three arguments are the same as rails `link_to` helper: link text, link href, and an html options hash. 

The fourth argument is a css selector telling thin man which element to remove, or where to place the response html if `replace_response` is set (see below).

The remaining arguments are optional named parameters, described below.

Thin man automatically sends `ajax_delete` links with the DELETE HTTP method.

## All the Options

`replace_response` a css selector telling Thin Man to place replace the contents of the target with the html response. If this is not set, the target will be removed.

`no_confirm` if this is set, Thin Man will not raise a browser confirm dialog when the delete link is clicked.

`custom_progress` if this is set, Thin Man will not show the default progress indicator, allowing you to implement custom behavior if you wish, or simple show no progress.

## Full Example

```HTML+erb
<%= ajax_delete '', user_group_path(user_group), {class: "my_custom_delete"},
      dom_target(user_group), replace_response: true, no_confirm: true,
      custom_progress: true %>
```

This link will delete the user_group join, replacing the contents of the user_group container with the response (presumably a form offering to recreate the join). The link will have the css class you created called `my_custom_delete`. There will be no confirm dialog when clicking the delete link, and no progress indicator will appear.