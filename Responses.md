## Default Response

```ruby
def edit
  render_ajax
end
```

The `render_ajax` controller method acts just like the normal Rails render method, but it defaults to rendering a partial with the same name as the action instead of a full page. In the example above, the partial named edit will be rendered.

You may supply any options you supply to Rails render method, like locals, status, etc.

```ruby
render_ajax locals: {user: @user}
```
You don't have to use render_ajax, it is merely a convenience. `render partial: 'my_partial'` works just the same.

## Error Response
If the request failed because of something sent by the requester, respond with a status of 409. This tells the Thin Man client to use the error target instead of the success target for the response. The most common case would be responding with the same form but displaying errors on incorrect fields:

```ruby
if @user.errors.any?
  render partial 'new', locals: {user: @user}, status: 409
end
```

## Flash Messages

If you want to respond with a flash message in addition to a representation of the resource, you can respond with JSON.

```ruby
render json: {
  html: render_to_string(partial: 'my_partial', locals: {user: @user}),
  flash_message: "You successfully updated your user profile" }
```

By default, the flash message will fade after a few seconds. If you want it to persist, add the `flash_persist` option:

```ruby
render json: {
  html: render_to_string(partial: 'my_partial', locals: {user: @user}),
  flash_message: "You successfully updated your user profile",
  flash_persist: true }
```

The ajax flash requires some configuration, see [[Configuration|Configuration#flash-messages]].

## Modal Response

```ruby
render json: {
  html: render_to_string(partial: 'my_partial', locals: {user: @user}),
  hooch_modal: true}
```

This example will render the response HTML in a [Hooch Modal](https://github.com/edraut/hooch/wiki/modals#ajax-modal). Naturally this example requires the installation and configuration of [Hooch](https://github.com/edraut/hooch/wiki)

## Execute Javascript on Client after Response

```ruby
  render json: {class_triggers: {"hooch.ReloadPage" => my_new_url}}
```

This example will instantiate a `hooch.ReloadPage` object, passing in my_new_url as a parameter. You can ask thin man to instantiate any javascript class and pass in any parameter you like.