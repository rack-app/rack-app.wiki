The provided example demonstrates how to integrate any Rack-based application into a `Rack::App` application.

### Overview

- **Mounting Mechanism**: The `mount_rack_based_application` method mounts a Rack-compliant application into a given `Rack::App` application. In the example, a `RackBasedApplication` is mounted.

- **Namespace and Mount Point**: The `namespace` method defines a specific namespace for the mounted application. In this case, the namespace `:mount` is used, and the application is mounted to the endpoint `/point`.

- **Endpoints Priority**: The example emphasizes that defined endpoints in the main application have a higher priority than the routes from the mounted applications. This means if there's a conflict between endpoint paths, the main application's endpoint will be prioritized.

- **Static and Dynamic Endpoints**: The `RackBasedApplication` defines static and dynamic endpoints. Static endpoints have a fixed path, while dynamic endpoints can vary based on the request path.

This example showcases the flexibility of `Rack::App` in integrating other Rack-based applications, allowing developers to modularize and structure their applications efficiently.

> app.rb

```ruby
require 'rack/app'
require './rack_based_application.rb'

class App < Rack::App
  
  mount_rack_based_application RackBasedApplication

  namespace :mount do
    mount_rack_based_application RackBasedApplication, :to => '/point'
  end
  
end
```

> app_spec.rb

```ruby
require 'spec_helper'
require 'rack/app/test'

describe  do
  
  include Rack::App::Test 
  rack_app App
  
  it { expect(get('/').body).to eq 'endpoints have bigger priority than mounted applications' }
  
  it { expect(get('/hello/world/test/endpoint').body).to eq 'Hello, World!' }
  it { expect(post('/hello/world/test/endpoint').body).to eq 'Hello, World!' }
  it { expect(put('/hello/world/test/endpoint').body).to eq 'Hello, World!' }
  it { expect(delete('/hello/world/test/endpoint').body).to eq 'Hello, World!' }
  it { expect(patch('/hello/world/test/endpoint').body).to eq 'Hello, World!' }
  it { expect(head('/hello/world/test/endpoint').body).to eq 'Hello, World!' }
  it { expect(options('/hello/world/test/endpoint').body).to eq 'Hello, World!' }
  
  it 'should mount to the correct namespace and mount point' do
    expect(get('/mount/point/hello/world/test/endpoint').body).to eq 'Hello, World!'
  end
  
  it { expect(get('/hello/world/to_you').body).to eq 'partially matching endpoint' }

end
```

> rack_based_application.rb

```ruby
class RackBasedApplication

  def self.call(env)
    new.call(env)
  end

  def call(env)

    request_path = env[::Rack::PATH_INFO]

    if request_path == '/'
      ['200', {'Content-Type' => 'text/html'}, ['static endpoint']]

    elsif request_path =~ /^\/users\/.*/
      ['200', {'Content-Type' => 'text/html'}, ['dynamic endpoint']]

    elsif request_path == '/hello/world/test/endpoint'
      ['200', {'Content-Type' => 'text/html'}, ['Hello, World!']]

    else
      ['404', {}, ['404 Not Found!']]

    end

  end

end
```
