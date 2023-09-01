# Rack-App Hooks Example

The provided example demonstrates the use of hooks in the `Rack::App` framework. Hooks allow developers to execute specific code blocks before or after the main execution of an endpoint.

## Before Hook

The `before` hook is utilized to set up or prepare resources before the main execution of an endpoint. In the example, this hook sets an instance variable `@say` with the value 'Hello.' This means that before the endpoint's main execution block runs, the `@say` variable is initialized and ready for use.

## After Hook

The `after` hook is designed to execute after the main execution block of an endpoint. In the example, the `after` hook is given the string 'after the execution block' as its content. This can be used for cleanup operations, logging, or any other tasks that need to be performed after the primary response has been generated.

## Endpoint Example

An endpoint `/say` is defined, which responds with a concatenated string of the `@say` instance variable and another variable `@word` with the value 'World.' The result of accessing this endpoint would be the "Hello, World!" followed by the message from the `after` hook.

Hooks in `Rack::App` offer a powerful way to manage and modify the request-response lifecycle, granting developers greater flexibility and control over the application's behavior.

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
