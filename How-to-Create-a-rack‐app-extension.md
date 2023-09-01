This example illustrates how to create an extension for the `Rack::App` framework. The code registers a new extension named 'rack_app_extension'. This extension includes endpoint and class methods from the `ExampleExtensionEndpointMethods` and `ExampleExtensionClassMethods` modules. Additionally, an endpoint method named `endpoint_method` is defined, which returns the string 'hello world'.

```ruby
Rack::App::Extension.register 'rack_app_extension'  do

  include ExampleExtensionEndpointMethods
  extend ExampleExtensionClassMethods

  def endpoint_method
    'hello world'  
  end 

  apply_extension :front_end
  
  helpers do # methods available in the templates
    def some_template_method
    end
  end
  
end
```
