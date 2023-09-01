The provided example demonstrates how to define a RESTful API endpoint in a `Rack::App` application.

### Overview

- **Route Parameters**: The endpoint is defined with a dynamic segment `:user_id`, allowing for retrieving specific users based on their ID. This is a common pattern in RESTful APIs to access resources based on unique identifiers.

- **Endpoint Logic**: The logic within the endpoint retrieves the `user_id` from the `params` and returns it. In a real-world scenario, this would typically involve fetching the user data from a database or another data source based on the provided ID.

This example provides a basic structure for using path parameters in `Rack::App`, showcasing the ease with which developers can create web services with dynamic routes and parameters.

```ruby
require 'rack/app'

class App < Rack::App

  desc 'get user'
  get '/users/:user_id' do
    params['user_id']
  end

end
```
