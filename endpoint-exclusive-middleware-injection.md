The provided example illustrates how to declare a middleware in `Rack::App` that affects only the subsequent endpoint.

### Overview

- **Middleware Declaration**: The `next_endpoint_middlewares` method is used to specify middlewares that should only affect the next endpoint defined in the application. This allows for fine-grained control over which endpoints are affected by specific middlewares.

- **Middleware Usage**: In the example, the `Middlewares::HeaderSetter` middleware is used to set the `Content-type` header to `application/json` for the subsequent endpoint.

- **Endpoint Example**: A single endpoint `/hello` is defined, which responds with a JSON object containing a key-value pair (`"hello" => "world"`). Due to the middleware declaration, this endpoint will have its `Content-type` header set to `application/json`.

This approach is particularly useful when developers want to apply specific middlewares to certain endpoints without affecting the entire application.

```ruby
require "json"
require "rack/app" # V5.3.0+

class App < Rack::App 
  
  next_endpoint_middlewares do |builder| 
    builder.use Rack::App::Middlewares::HeaderSetter, "Content-type" => "application/json"
  end
  
  get '/hello' do 
    JSON.dump({"hello" => "world"})
  end
  
end
```
