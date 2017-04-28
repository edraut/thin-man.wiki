Instant Links trigger immediately upon loading. A common use case is breaking up a larger page into multiple requests, especially for content not immediately visible on load, like modals, footers, carousel images, etc.

```HTML+erb
<%= ajax_link_now('',extended_content_path,{}, '#extended_content') %>
```

In this example, the extended content will be loaded after the initial page load has completed. This keeps request size down and improved user experience by shortening initial page load time. It is best if the extended content is not initially visible on page load, requiring some action by the user to reveal it, like scrolling or clicking an expander.

## All the Options

### Enforcing load order of a group of instant links
This is helpful when you want to load a list in order so the ones at the top load first, and on down to the bottom in order.

`sequence_group` is a label for a group of instant_links that should be loaded in order. It only works if each link also sets a unique `sequence_number`.

`sequence_number` is a unique sequence integer used to tell thin_man the order a group of instant_links should be loaded in. **IMPORTANT**: sequence number is zero-indexed, if there is no member of a group with the number 0 the group will never load. 

#### Uniqueness Requirement!
The combination of `sequence_group` and `sequence_number` must be unique, or thin_man will not be able to load all the instant links correctly.