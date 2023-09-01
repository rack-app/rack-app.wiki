# Middlewares

The provided example demonstrates middleware integration within a `Rack::App` application. Middleware are software components that process requests and responses before they reach the main application logic or after they leave it.

### Overview

- **Middleware Integration**: The `middleware` method defines and integrates middleware into the application. This method accepts a block where the middleware components are added using the `use` method.

- **Custom Middleware**: In the example, a custom middleware is defined using a lambda function. This middleware sets a custom environment variable (`'custom'`) with the value `'value'`.

- **Endpoints**: Two endpoints are defined in the example:
  - `/first_endpoint`: This endpoint retrieves the value of the custom environment variable set by the middleware and returns it.
  - `/last_endpoint`: This endpoint uses the `"rack/show_status"` middleware, a built-in Rack middleware to display the request status.

Middleware in `Rack::App` offers a powerful mechanism to add functionalities like logging, authentication, caching, and more without altering the main application logic.

```ruby
require "rack/app"
class App < Rack::App
  
  get '/first_endpoint' do
    request.env['custom']
  end

  middlewares do |builder|
    builder.use(->env{ env['custom']='value' })
  end

  get '/last_endpoint' do
    request.env['custom']
  end
  
  require "rack/show_status"
  use Rack::ShowStatus

end
```