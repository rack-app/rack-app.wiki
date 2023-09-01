The provided example demonstrates how to set up a simple website using the `Rack::App` framework with the `Rack::App::FrontEnd` extension.

### Overview

- **FrontEnd Extension**: The `Rack::App::FrontEnd` extension is applied to the application, allowing for the rendering of templates and layouts.

- **Helper Method**: A helper method `method_that_can_be_used_in_template` is defined, which returns the string 'hello world!'. This method can be invoked within templates to display dynamic content.

- **Layout Configuration**: The `layout` method specifies the layout template to be used for rendering views. In this case, the layout is set to `'layout.html.erb'`.

- **Endpoint Definition**: An endpoint at the root path (`/`) is defined. This endpoint renders the content of `./app/index.html` and wraps it with the specified layout if one is provided.

This example provides a basic introduction to setting up a simple website using `Rack::App`, showcasing the ease with which developers can render HTML content with optional layouts.

```ruby
require 'rack/app'
require 'rack/app/front_end'

class App < Rack::App
  
  apply_extensions :front_end

  helpers do

    def method_that_can_be_used_in_template
      'hello world!'
    end

  end

  # use ./app/layout.html.erb as layout, this is optionable
  layout 'layout.html.erb'

  # at '/' the endpoint will serve (render)
  # the ./app/index.html content as response body and wrap around with layout if layout is given
  get '/' do
    render 'index.html'
  end

end
```