# Mounting and Resources

The example demonstrates organizing and mounting different resources or sub-applications within a primary `Rack::App` application.

## Overview

- **Mounting Sub-Applications**: The `mount` method integrates other `Rack::App` classes (sub-applications) into the main application. In the example, a `Child` class is mounted to the `/child` endpoint.

- **Namespaces**: The `namespace` method allows you to group related endpoints under a common prefix. In the example, a namespace `/affects_mounting_too` is defined, and within it, an endpoint from the `NotChild` class is mounted to `/not_child.`

- **Endpoints**: The main application defines a root endpoint (`/`) that responds with the string 'some root endpoint.' The `Child` class also defines an endpoint `/some` that responds with 'Hello, World!'.

This example highlights the flexibility of `Rack::App` in structuring and organizing different resources, making it easier to manage and scale applications with multiple components or functionalities.

> app.rb

```ruby
require "rack/app"

class App < Rack::App

  require_relative 'app_child'
  require_relative 'app_not_child'

  mount App::Child, to: '/child'
  
  namespace '/affects_mounting_too' do 
    mount App::NotChild, to: '/not_child'
  end 
  
  get '/' do
    'some root endpoint'
  end

end
```

> app_child.rb

```ruby
class App::Child < App
  namespace '/some' do
    desc 'sample endpoint in subapp1'
    get '/endpoint' do
      'Hello, World!'
    end
  end
end
```

> app_not_child.rb

```ruby
class App::NotChild < Rack::App

  get do
  end

  post do
  end

  put do
  end

  delete do
  end

end
```