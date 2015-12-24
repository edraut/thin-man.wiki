Thin Man is a library of AJAX behaviors with Rails helpers. It is completely independent of your look-and-feel, you can bind a behavior to your own dom elements with your own css.

__Keep Requests and Responses Simple.__
The basic principle of Thin Man apps is to have a single request and a single response for a single resource.

__Handle Side Effects with Foreign Office.__
If your request has side effects, you'll want to use [Foreign Office](https://github.com/edraut/foreign-office/wiki) to allow your server to broadcast state changes that have side effects on the page, like updating calculated or redundant values, loading or replacing related page sections, etc.

## Install It

In your gemfile

```ruby
gem 'thin_man'
```

## Use it

```HTML+ERB
<%= ajax_link 'edit', edit_user_path(user), {}, dom_target(user) %>
```

## Full Documentation
* [[Configuration|Configuration]]
* [[Links|Links]]
* [[Insntant Links|Instant Links]]
* [[Forms|Forms]]
* [[Delete|Delete]]
* [[Responses|Responses]]
* [[Dom Structure|Dom Structure]]