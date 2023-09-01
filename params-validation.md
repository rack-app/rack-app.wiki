The provided example demonstrates how to validate parameters in a `Rack::App` application, ensuring that incoming data meets specific criteria before processing.

### Overview

- **Validated Params Block**: The `validated_params` block is used to define endpoint-specific requirements. It creates a `validated_params` content by validating the params, eliminating the need for manual parsing afterward.

- **Custom Parsers**: If you need to use a custom parser, such as JSON, you can do so. There are two requirements:
  1. Implement the `.parse(unserialized_string)` interface.
  2. Raise any kind of exception if the given string is malformed.

- **Accessing Validated Params**: Within the endpoint block, you can access the validated values using the `validated_params` method.

- **Endpoint Example**: An endpoint `/validated` is defined using the `validated_params` method to access the validated data. The endpoint responds with the string 'OK'.

This example clearly demonstrates how to validate incoming parameters in `Rack::App,` ensuring data integrity and reducing the risk of processing invalid or malicious data.

```ruby
require 'rack/app' # v4+

class App < Rack::App
  
  desc 'validated endpoint with params parsing'
  validate_params do
    required 'dogs', :class => Array, :of => String, :desc => 'dog names', :example => ['pug']
    optional 'numbers', :class => Array, :of => Integer, :desc => 'some number', :example => [1,2,3]
    optional 'number', :class => Integer, :desc => 'one number alone', :example => 123
    optional 'numeric', :class => Numeric, :description => 'float and integer number'
    optional :dunno, :class => String
    optional :some_json_content, :class => JSON
  end
  get '/validated' do
    validated_params #=> {"dog" => ['pug'], "numbers" => [1,2,3], "number" => 123, "dunno" => nil, ... }
    
    'OK'
  end
  
end
```