This example showcases how to set up authentication for an API using the `Rack::App` framework in conjunction with the `Escher` library. The code initializes the `Escher::RackMiddleware` with Escher authentication and credential updating configurations. The `YourAwesomeApp` class, which inherits from `Rack::App`, demonstrates how to use middleware at the controller or app level. It also provides endpoints like `/whoami` and `/users` that utilize the authentication setup.

```ruby
require 'rack/app'
require 'escher'
require 'escher-keypool'
require 'escher/rack_middleware'

Escher::RackMiddleware.config do |c|
  c.add_escher_authenticator { Escher::Auth.new(Credential::Scope, Credential::AuthOptions) }
  c.add_credential_updater { Escher::Keypool.new.get_key_db }
end

class YourAwesomeApp < Rack::App

  # for controller/App level
  middleware do |builder|
    builder.use Escher::RackMiddleware
  end

  get '/whoami' do
    request.env['request.api_key_id']
  end


  get '/users' do
    JSON.dump(User.all)
  end

  get 'users/:user_id' do
    JSON.dump(User.find(params['user_id']))
  end

end

#or from global
# use Escher::RackMiddleware
run YourAwesomeApp
```
