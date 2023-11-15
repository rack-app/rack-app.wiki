# rack-app



## simple example

The provided example offers a basic introduction to setting up a `Rack::App` application with two endpoints.

#### Overview

- **Endpoint Definition**: The `desc` method describes the endpoint. In this case, the description is 'health check endpoint'.

- **Root Endpoint**: The root endpoint (`/`) responds with the string 'OK.' This endpoint is commonly used as a health check or status endpoint in web applications to verify that the service is running quickly.

- **Hello Endpoint**: Another endpoint (`/hello`) is defined, which response with the string 'Hello World'. This is a basic example of defining an endpoint and its response in `Rack::App.`

This example provides a straightforward introduction to `Rack::App,` showcasing the simplicity and ease with which developers can set up web services.

```ruby
require 'rack/app'

class App < Rack::App

  desc 'health check endpoint'
  get '/' do
    'OK'
  end

  get '/hello' do
    'Hello World'
  end

end
```

## knowledge

## rack-app



### simple example

The provided example offers a basic introduction to setting up a `Rack::App` application with two endpoints.

##### Overview

- **Endpoint Definition**: The `desc` method describes the endpoint. In this case, the description is 'health check endpoint'.

- **Root Endpoint**: The root endpoint (`/`) responds with the string 'OK.' This endpoint is commonly used as a health check or status endpoint in web applications to verify that the service is running quickly.

- **Hello Endpoint**: Another endpoint (`/hello`) is defined, which response with the string 'Hello World'. This is a basic example of defining an endpoint and its response in `Rack::App.`

This example provides a straightforward introduction to `Rack::App,` showcasing the simplicity and ease with which developers can set up web services.

```ruby
require 'rack/app'

class App < Rack::App

  desc 'health check endpoint'
  get '/' do
    'OK'
  end

  get '/hello' do
    'Hello World'
  end

end
```

### knowledge



## payload streaming

The example demonstrates handling streaming payloads in a `Rack::App` application. Streaming payloads are helpful when dealing with large amounts of incoming data that should be processed in chunks rather than loading the entire payload into memory.

#### Overview

- **Payload to File**: The `payload_to_file` method streams the incoming payload directly to a file. In the example, an endpoint `/payload_to_file` is defined, which streams the incoming payload to the file located at `'/out/file/path'`.

- **Payload Stream Receive**: The `payload_stream` method processes the incoming payload in chunks. Each chunk is passed to the provided block for processing. In the example, an endpoint `/payload_stream_receive` is defined, which prints each chunk of the payload to the console using the `puts` method.

This configuration provides a way to efficiently handle large payloads by processing them in chunks, reducing memory consumption and allowing for real-time processing of incoming data.

```ruby
require 'rack/app'

class App < Rack::App
  
  get '/payload_to_file' do
    payload_to_file('/out/file/path')
  end
  
  get '/payload_stream_receive' do 
    payload_stream{|chunk| puts(chunk) }
  end
  
end
```


## Middlewares

## Middlewares

The provided example demonstrates middleware integration within a `Rack::App` application. Middleware are software components that process requests and responses before they reach the main application logic or after they leave it.

#### Overview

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

## URL path parameters

The provided example demonstrates how to define a RESTful API endpoint in a `Rack::App` application.

#### Overview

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


## Rack::App CLI example command declaration

This example demonstrates how to declare a command-line interface (CLI) command using the `Rack::App` framework. The code defines a command named `test` with a description indicating its purpose. The command also accepts an option `-c` or `--content [STRING]` that allows users to add content to a test file. The action block specifies the behavior of the command when it's executed, in this case, printing the file path to the standard output.

```ruby
require 'rack/app'

class App < Rack::App
  
  cli do 
     
    command :test do
      
      description "it's a sample test cli command"
  
      option '-c', '--content [STRING]', 'add content to test file the following string' do |string|
        options[:append]= string
      end
  
      action do |file_path|
        options[:append] ||= 'default'
  
        $stdout.puts options[:append],file_path
      end
  
    end
    
  end 
  
end
```


## How to Create a rack‐app extension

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


## getting‐started

## Rack-App Beginner's Guide 🌱

Welcome to the world of Rack-App! You're in the right place if you're new to this framework. 
This guide will walk you through the basics of setting up and building your first Rack-App application.

### What is Rack-App?

Rack-App is a lightweight web framework designed to simplify web development. With its modular approach, you can build everything from simple web pages to complex web applications.

### Prerequisites

Before diving in, make sure you have:

- Basic knowledge of Ruby programming.
- Ruby installed on your machine.
- Familiarity with web development concepts.

### Step-by-Step Guide

#### 1. Installation

To get started, you'll need to install the Rack-App gem:

```bash
gem install rack-app
```

#### 2. Creating Your First App

Create the following files:

> config.ru
```ruby
require 'rack/app'

class MyApp < Rack::App

  get '/' do
    'Hello, Rack-App!'
  end

end

run MyApp
```

This code defines a simple Rack-App application with a single endpoint that responds to HTTP GET requests at the root path (`/`).

> Gemfile
```Gemfile
source 'https://rubygems.org'

gem 'rack'
gem 'rack-app'
```

This specifies your dependencies on rack and rack-app.
You can install your dependencies using the bundler tool.

```bash
bundle install
```

#### 3. Running Your App

To run your app, navigate to the directory containing `config.ru` in your terminal and execute:

```bash
bundle exec rackup
```

Your app should now be running at `http://localhost:9292`. Open this URL in your browser and see the message 'Hello, Rack-App!'.
> The port may vary based on the chosen web server and your local environment variable settings.

#### 4. Exploring Further

Now that you have a basic app up and running, you can explore more features:

- **Defining More Endpoints**: Add more routes using methods like `get`, `post`, `put`, and `delete`.
- **Using Parameters**: Capture dynamic segments in your URL using `:param_name` in your route definition.
- **Middleware**: Enhance your app's functionality using middleware.

#### 5. Dive Deeper

As you become more comfortable with the basics, you can delve into more advanced topics:

- **Extensions**: Enhance your app's capabilities using Rack-App extensions.
- **Authentication**: Secure your app using authentication mechanisms like Basic Auth or Escher.
- **Streaming & Payloads**: Learn how to efficiently handle streaming and large payloads.

You should be able to find examples for all of them on the rack-app Wiki.

### Wrapping Up

Congratulations on building your first Rack-App application! 
As you continue your journey, remember that the Rack-App community is here to support you.
If you are stuck, just open an issue with the `help-wanted` tag.
Don't hesitate to seek help; share your projects!

Happy coding! 🎉

## streaming

The provided example demonstrates how to implement streaming in a `Rack::App` application.

#### Overview

- **Streaming Mechanism**: The example showcases an endpoint that streams data. Streaming is particularly useful when dealing with large datasets or real-time data, as it allows data to be sent in chunks rather than waiting for the entire dataset to be ready.

- **Endpoint Definition**: An endpoint `/streaming` is defined. Within this endpoint, data is fetched from a model (presumably a database model) based on specific criteria (`something => true`). The data is then streamed out to the client.

- **Serialization**: A custom serializer is defined using the `serializer` method, which converts objects to their JSON representation using the `JSON.dump` method.

This example provides a basic introduction to streaming in `Rack::App`, showcasing the ease with which developers can send data in a streaming fashion, optimizing for performance and user experience.

```ruby
require "json"
require "rack/app"
class App < Rack::App
  
  serializer { |obj| JSON.dump(obj) } 
  
  get '/streaming' do
    dataset = Model.where({something => true})
    stream do |out|
      out << dataset.next # {:something => true, ...}
    end
  end 
end
```

## async jobs with worker extension

## Worker Extension

The provided example introduces the worker extension for the `Rack::App` framework. This extension allows for asynchronous processing of tasks, leveraging RabbitMQ as a message broker.

#### Overview

- **Simple Usage**: The worker extension can be started using the command `$ rack-app workers start`. The `-d` flag can be used to run it as a background service. The daemonized process can be stopped with `$ rack-app workers stop.`

- **RabbitMQ Integration**: The workers use RabbitMQ for message brokering, allowing for easy horizontal scaling of workers. By default, the worker will scale vertically on the server based on load requirements.

- **Environment Variables Configuration**: Various environment variables can be set to configure the worker's behavior:
  - `RABBITMQ_URL`: Required for connecting to RabbitMQ.
  - `WORKER_QOS`: Manages message prefetching to a consumer (default is 50).
  - `WORKER_HEARTBEAT_INTERVAL`: Time delay between consumer creation/removal based on queue size demand.
  - `WORKER_MAX_CONSUMER_NUMBER`: Limits the maximum count of worker processes.
  - `WORKER_LOG_LEVEL`: Sets the log output level for extension messages.
  - `WORKER_STDOUT` & `WORKER_STDERR`: Configure output for standard output and error respectively.
  - `WORKER_NAMESPACE`: Used when multiple applications are on the same server to ensure unique queue parts.
  - `WORKER_CLUSTER`: Optional variable to define worker clusters, useful for separate databases or backup systems.

- **Endpoint Example**: An endpoint `/` is defined, which sends a payload to workers. Another endpoint `/sleepy` simulates a time-consuming task.

This worker extension provides a robust mechanism for offloading tasks to background workers, ensuring that the main application remains responsive even when processing heavy or time-consuming tasks.

```ruby
require 'rack/app'
require 'rack/app/worker'
class App < Rack::App

    apply_extensions :worker

    worker :payload_saver do

      def persist_payload(payload, hash_with_sym)
        puts 'event received'
        File.write(hash_with_sym[:file_path], YAML.dump([payload, hash_with_sym]))
      end

    end

    worker :sleepy do

      def some_heavy_lifting_that_takes_time
        Kernel.sleep(5)
      end

    end

    get '/' do
      workers[:payload_saver].send.persist_payload(payload, {:file_path => params['file_path']})
    end

    get '/sleepy' do
      workers[:sleepy].send.some_heavy_lifting_that_takes_time
    end
    
end

run App
```

## how to add support for different formats

The provided example demonstrates how to add support for different content formats in a `Rack::App` application. This is achieved using the `formats` method, which allows you to define responses based on specific file extensions or content types.

In the example:
- The `formats` method is used to specify how the application should respond to requests with specific extensions, for example, on `.yaml` extension. When such a request is received, the application responds with content of type `application/x-yaml`. The content is generated by converting the provided object (`obj`) to YAML format using the `YAML.dump()` method.
- A default format is also specified, which will be used if no specific format matches the request. In this case, the default response is the string representation (`inspect`) of the provided object.
- An endpoint `/test` is defined, which responds with a simple hash containing a key-value pair.

This approach allows for flexibility in serving content in different formats based on the request, making it easier to support various clients or use cases requiring different content types.

```ruby
require "rack/app"

class App < Rack::App
  
  formats do
    on '.yaml', 'application/x-yaml' do |obj|
      YAML.dump(obj)
    end
    
    default 'optional default content type' do |obj|
      obj.inspect
    end 
  end

  get '/test' do
    {"type" => "something"}
  end
  
end 

run App 
```

## Serving Files

The provided example showcases the use of the `serve_file` helper method within the `Rack::App` framework. This helper is designed to serve files directly from the server to the client.

In the example, an endpoint `/serve_file` is defined. When this endpoint is accessed, it uses the `serve_file` helper to send the contents of a file located at `/path/to/file` to the client. This can be particularly useful for serving static files, such as images, stylesheets, or scripts, directly from your Rack::App application without the need for additional static file servers or middleware.

The `serve_file` method ensures that the file is streamed efficiently to the client, making it a convenient tool for serving larger files or when direct file access is required.

```ruby
require 'rack/app'

class App < Rack::App

  desc 'endpoint to serve file back as stream'
  get '/serve_file' do
    serve_file '/path/to/file'
  end
    
end
```

## Logger Extension

## Logger Extension

The provided example introduces the logger extension for the `Rack::App` framework. This extension offers a straightforward logging implementation, primarily writing logs to the standard output (`STDOUT`).

### Overview

- **X-Request-Id**: If the `X-Request-Id` header is present in the incoming request, the logger will use this ID in the log lines instead of generating a new one.
  
- **Formatting**: When a hash format is provided to the logger, it will output logs in JSON format, provided a JSON library is available.

### Endpoint Example

The logger extension is applied to a `Rack::App` class in the given code snippet. An endpoint is defined, and within its execution block, the logger's `info` method is used to log a message 'Hello, World!' along with a key-value pair (`:some_key => 'value'`). The endpoint then responds with the string 'OK'.

This example demonstrates the ease of integrating logging capabilities into a `Rack::App` application, allowing developers to monitor and trace requests efficiently.

```ruby
require "rack/app"
class App < Rack::App

  # requires v5 >= rack-app 
  apply_extension :logger
  
  get do
    logger.info 'Hello, World!'
    logger.info :some_key => 'value'

    'OK'
  end
end 
```


## API Authentication (Escher Example)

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

##or from global
## use Escher::RackMiddleware
run YourAwesomeApp
```


## Basic Authentication

The example demonstrates how to implement basic authentication in a `Rack::App` application.

#### Overview

- **Middleware Integration**: The `middleware` block integrates middleware into the application. In this case, the `Auth::Basic` middleware handles basic authentication.

- **Authentication Mechanism**: The `Auth::Basic` middleware is configured with a "Restricted Area" realm. It checks if the provided username and password match the expected values. In the example, the predicted username and password are set to 'admin.'

- **Endpoint Definition**: An endpoint at the root path (`/`) is defined. When accessed with valid authentication credentials, this endpoint responds with the string 'hello world Rack::App.'

Basic authentication is a simple authentication scheme built into the HTTP protocol. It is based on a challenge-response mechanism that involves the following steps:
1. A client sends an HTTP request to a server.
2. If the server requires authentication for the requested resource, it responds with a `401 Unauthorized` status code and a `WWW-Authenticate` header field.
3. The client sends another HTTP request with an `Authorization` header field containing the credentials (a base64-encoded username and password pair).
4. The server then processes the credentials and, if they are valid, responds with the requested resource.

This example provides a basic introduction to setting up basic authentication in `Rack::App,` ensuring that only authorized users can access specific resources.

```ruby
require 'rack/app'

class App < Rack::App

  middlewares do |b|
    
    b.use Rack::Auth::Basic, "Restricted Area" do |username, password|
      [username, password] == ['admin', 'admin']
    end
    
  end

  desc 'example static endpoint'
  get '/' do
    'hello world Rack::App'
  end

end

run App
```

## Serving Files (as endpoints)

## Rack-App Media Server Controller

The provided example introduces a `MediaServerController` for the `Rack::App` framework, focusing on serving static files and assets.

### Serving Files From A Path

- **Project Root Public Folder**: The controller is set up to serve files from the `public` folder located at the project root. This is achieved using the `serve_files_from` method with the argument `'/public'`.


```ruby
require 'rack/app'

class MediaServerController < Rack::App

  # This will serve files from the project root public folder
  # One folder can only be mounted to one mount point. in this case '/'
  serve_files_from '/public'

end

run MediaServerController
```

#### Specifying the mounting path

- **Assets Folder**: The controller mounts the `assets` folder relative to the `media_server_controller` directory. This means the assets located in the `./media_server_controller/assets/**/*` will be accessible via the `/assets` endpoint in the application.

```ruby
require 'rack/app'

class MediaServerController < Rack::App

  # This will mount the assets folder from the relative "media_server_controller" directory
  # ("./media_server_controller/assets/**/*") and mount to the current controller /assets mount point
  serve_files_from 'assets', to: '/assets'

end

run MediaServerController
```


### Static Endpoints

- **Project Root WWW Folder**: The `mount_directory` method creates static endpoints for each file in the `www` folder located at the project root. This approach offers faster access and allows the same mount point to be used with other folder mountings. However, a trade-off is that new content added to the directory might not be immediately served.

This example highlights the flexibility and ease with which `Rack::App` can be set up to serve static content, making it suitable for applications that must deliver assets, media, or other static files.

```ruby
require 'rack/app'

class MediaServerController < Rack::App

  # This will create static endpoints for each file in the project_root/www folder
  # This will be faster and mountable to the same mount point,
  # with other folders mounting at the price that new content will not be served from the directory
  mount_directory '/www'

end

run MediaServerController
```


## Hooks

## Rack-App Hooks Example

The provided example demonstrates the use of hooks in the `Rack::App` framework. Hooks allow developers to execute specific code blocks before or after the main execution of an endpoint.

### Before Hook

The `before` hook is utilized to set up or prepare resources before the main execution of an endpoint. In the example, this hook sets an instance variable `@say` with the value 'Hello.' This means that before the endpoint's main execution block runs, the `@say` variable is initialized and ready for use.

### After Hook

The `after` hook is designed to execute after the main execution block of an endpoint. In the example, the `after` hook is given the string 'after the execution block' as its content. This can be used for cleanup operations, logging, or any other tasks that need to be performed after the primary response has been generated.

### Endpoint Example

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


## endpoint exclusive middleware injection

The provided example illustrates how to declare a middleware in `Rack::App` that affects only the subsequent endpoint.

#### Overview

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


## payload configuration   serialization

The example demonstrates how to configure the payload parsing logic in a `Rack::App` application. Payload parsing is essential when dealing with incoming request data, especially when handling different content types.

#### Overview

- **Payload Configuration**: The `:payload` block defines how the application should parse incoming payloads. This configuration affects every endpoint within the application.

- **Custom Parsing Logic**: The `parser` block allows for the creation of custom parsing logic. The `:on` method, followed by a content type, specifies how a particular content type should be parsed. In the example, a custom content type "x-custom-content-type" is parsed using a custom parser, `MyCustomContentTypeParser.`

- **Common Request Formats**: The `:accept` method is used to specify standard request formats that the application should recognize. In this example, JSON and URL-encoded formats are accepted.

- **Payload Behavior**: The configuration alters the default behavior of the `payload` method. Instead of a string, it will return a parsed object based on the content type and the defined custom parsers.

- **Handling Unsupported Media Types**: The example also touches upon handling unsupported media types using the `reject_unsupported_media_types` method. This will cause the request to be rejected during parsing if an unsupported media type is encountered.

This configuration provides flexibility in handling different content types and customizing the payload parsing behavior to suit the application's needs.

```ruby
require 'rack/app'
class App < Rack::App

  payload do
    # everything is optional here, nothing required,
    # this block only tell about how the parser can be configurated.
    parser do

      accept :json, :www_form_urlencoded

      on "x-custom-content-type" do |io|
        MyCustomContentTypeParser.load(io)
      end 
     
      on_unknown_media_types do |io|
        io.read
      end
      
    end
  end

  desc 'health check endpoint'
  get '/' do
    payload #> is an object based on the content type and the defined custom parsers
  end

end
```

```ruby
require 'rack/app'
class App < Rack::App

  payload do
    parser do
      accept :json, :www_form_urlencoded

      # this will cause to reject the request on unsupported media type
      # while payload is being parsed
      reject_unsupported_media_types  
    end
  end

  desc 'health check endpoint'
  get '/' do
    payload #> 
  end

end
```

> json stream

```ruby
require 'rack/app' 
class App < Rack::App 
  payload do
    configure_parser do
      # Supported content types for newline delimited json stream
      # "application/jsonstream",
      # "application/stream+json",
      # "application/x-json-stream"
      accept :json_stream
      reject_unsupported_media_types
    end
  end

  get '/' do
    # payload is a request stream object now, that behave fully for enumerable method chains
    payload.each.with_index do |o, i|
      # some heavy work with each stream element 
    end
    "OK" 
  end
end
```

## simple website

The provided example demonstrates how to set up a simple website using the `Rack::App` framework with the `Rack::App::FrontEnd` extension.

#### Overview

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

## Project Root Path helper (PWD)

The provided example demonstrates the use of the `pwd` helper method from the `Rack::App::Utils` module. This method is designed to generate absolute paths based on the project's root directory. The method constructs a path by joining them together by supplying a series of string arguments, starting from the project's root.

For instance, calling `pwd('from', 'project', 'root')` would yield an absolute path like `YOUR_PROJECT_ROOT_PATH/from/project/root`. Similarly, using `pwd('spec', 'fixtures', 'raw.txt')` would result in `YOUR_PROJECT_ROOT_PATH/spec/fixtures/raw.txt`.

This utility is particularly useful for ensuring consistent file and directory referencing within a Rack::App project, regardless of where the application is executed.

```ruby
require 'rack/app'

Rack::App::Utils.pwd('from','project','root') #> YOUR_PROJECT_ROOT_PATH/from/project/root
Rack::App::Utils.pwd('spec', 'fixtures', 'raw.txt') #> YOUR_PROJECT_ROOT_PATH/spec/fixtures/raw.txt
```



## Mounting and Resources

The example demonstrates organizing and mounting different resources or sub-applications within a primary `Rack::App` application.

### Overview

- **Mounting Sub-Applications**: The `mount` method integrates other `Rack::App` classes (sub-applications) into the main application. In the example, a `Child` class is mounted to the `/child` endpoint.

- **Namespaces**: The `namespace` method allows you to group related endpoints under a common prefix. In the example, a namespace `/affects_mounting_too` is defined, and within it, an endpoint from the `NotChild` class is mounted to `/not_child.`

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

## redirect_to helper

The provided example showcases the `redirect_to` helper in the `Rack::App` framework. This helper facilitates the redirection of requests to different endpoints or external URLs.

#### Overview

- **Redirection Mechanism**: The `redirect_to` helper redirects incoming requests to a specified path or URL.

- **Endpoint Example**: In the given code snippet, two endpoints are defined:
  - `/hello`: This endpoint responds with the 'Hello there!'.
  - `/go_somewhere_else`: This endpoint uses the `redirect_to` helper, but the target location for the redirection is not visible in the provided content.

The `redirect_to` helper is particularly useful for scenarios where you want to guide the user to a different location based on certain conditions, such as authentication checks, resource availability, or other business logic.

```ruby
require 'rack/app'

class App < Rack::App

  get '/hello' do
    'Hello there!'
  end 
    
  get '/go_somewhere_else' do 
    redirect_to '/hello'
  end 
  
end
```

## Home

## Welcome to the Rack-App Wiki! 🎉

Hello there, and welcome to the official wiki for the Rack-App framework! Whether you're a seasoned developer or just starting, we're thrilled to have you here. This wiki is designed to be your go-to resource for everything related to Rack-App.

### What is Rack-App?

Rack-App is a versatile web framework designed to make web development a breeze. With its intuitive syntax and powerful features, you can quickly build robust web applications.

### Why Use Rack-App?

- **Simplicity**: With its straightforward setup and clear documentation, you can start quickly.
- **Flexibility**: Whether you're building a small website or a large-scale web application, Rack-App has covered you.
- **Community**: Join a vibrant community of developers who are passionate about their craft and using rack-app.

### Getting Started

If you're new to Rack-App, we recommend starting with our [Beginner's Guide](https://github.com/rack-app/rack-app/wiki/getting%E2%80%90started). 
You can also find examples and How-tos in this wiki!

### Contribute to the Wiki

This wiki is a collaborative space, and we encourage contributions from our community. If you have tips, tricks, or tutorials you'd like to share, please feel free to add them. Your insights and expertise will benefit everyone!

### Questions or Feedback?

Got a question or some feedback? Don't hesitate to reach out. We value your input and are always looking to improve.

### Final Thoughts

Thank you for being a part of our community. Together, we can make Rack-App the best it can be. Happy coding! 🚀


## How to mount any Rack based application into Rack::App

The provided example demonstrates how to integrate any Rack-based application into a `Rack::App` application.

#### Overview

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


## params validation

The provided example demonstrates how to validate parameters in a `Rack::App` application, ensuring that incoming data meets specific criteria before processing.

#### Overview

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

## CLI example command declaration

The provided example demonstrates how to declare a command-line interface (CLI) command within a `Rack::App` application.

#### Overview

- **CLI Integration**: The `cli` block defines CLI-specific configurations and commands for the application.

- **Command Definition**: The `command` method declares a new CLI command. In this example, a command named `:test` is defined.

- **Command Description**: The `description` method briefly describes the command. The description of the `:test` command is " a sample test cli command".

- **Command Options**: The `option` method is used to specify command-line options for the command. In this case, an option `-c` (or `--content [STRING]`) is defined, which allows users to "add content to test file the following string".

- **Command Action**: The `action` block defines what should happen when executing the command. In the provided content, the action block seems to be setting a `file_path` and printing something to the standard output, but the exact details are not fully visible.

This example provides a basic introduction to defining CLI commands in `Rack::App`, showcasing the ease with which developers can extend their web applications with command-line functionalities.

```ruby
require 'rack/app'

class App < Rack::App
  
  cli do 
     
    command :test do
      
      description "it's a sample test cli command"
  
      option '-c', '--content [STRING]', 'add content to test file the following string' do |string|
        options[:append]= string
      end
  
      action do |file_path|
        options[:append] ||= 'default'
  
        $stdout.puts options[:append],file_path
      end
  
    end
    
  end 
  
end
```