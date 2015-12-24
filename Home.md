Thin Man is a library of AJAX behaviors with Rails helpers. It is completely independent of your look-and-feel, you can bind a behavior to your own dom elements with your own css. The basic principle of Thin Man apps is to have a single request and a single response for a single resource. If your request has side effects, you'll want to use [Foreign Office](https://github.com/edraut/foreign-office/wiki) to allow your server to broadcast state changes that have side effect on the page, like updating calculated or redundant values, loading new page sections, etc.

## Install It

In your gemfile

```ruby
gem 'thin_man'
```

## Use it

```HTML+ERB
<ul <%= tab_set('user_tab', type: :ajax, default_tab: params[:user_tab] || 'profile') %> class="my_tab_class">
  <li <%= tab_trigger('profile') %> href="<%= profile_user_path(user) %>>Profile</li>
  <li <%= tab_trigger('friends') %> href="<%= friends_user_path(user) %>>Friends</li>
  <li <%= tab_trigger('posts') %> href="<%= posts_user_path(user) %>>Posts</li>
</ul>

<section class="my_content_class" <%= tab_content('profile') %>></section>
<section class="my_content_class" <%= tab_content('friends') %>></section>
<section class="my_content_class" <%= tab_content('posts') %>></section>
```

## Documentation
* [[Links|Links]]
* [[Forms|Forms]]
