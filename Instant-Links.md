Instant Links trigger immediately upon loading. A common use case is breaking up a larger page into multiple requests, especially for content not immediately visible on load, like modals, footers, carousel images, etc.

```HTML+erb
<%= ajax_link_now('',extended_content_path,{}, '#extended_content') %>
```

In this example, the extended content will be loaded after the initial page load has completed. This keeps request size down and improved user experience by shortening initial page load time. It is best if the extended content is not initially visible on page load, requiring some action by the user to reveal it, like scrolling or clicking an expander.