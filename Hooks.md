# Rack-App Hooks Example

The provided example demonstrates the use of hooks in the `Rack::App` framework. Hooks allow developers to execute specific code blocks before or after the main execution of an endpoint, providing a mechanism for setting up or cleaning up resources, modifying request or response data, or performing other tasks.

In the example:
- The `before` hook is used to set an instance variable `@say` with the value 'Hello' before the main execution of the endpoint.
- The `after` hook is defined to execute after the main execution block, and it's given the string 'after the execution block' as its content.
- An endpoint `/say` is defined, which response with a concatenated string of the `@say` instance variable and another variable `@word` with the value 'World'.

The result of accessing the `/say` endpoint would be the string "Hello, World!" followed by the message from the `after` hook.

Hooks in `Rack::App` provide a powerful way to manage and modify the request-response lifecycle, allowing for greater flexibility and control over the application's behavior.

```ruby
require "rack/app"
class App < Rack::App 
  
  before { @say = 'Hello' }
  before { @word = 'World' }
  after { 'after the execution block' }

  get '/say' do
    "#{@say}, #{@word}!"
  end

end 
```
