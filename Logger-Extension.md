# Logger Extension

The provided example introduces the logger extension for the `Rack::App` framework. This extension offers a straightforward logging implementation, primarily writing logs to the standard output (`STDOUT`).

## Overview

- **X-Request-Id**: If the `X-Request-Id` header is present in the incoming request, the logger will use this ID in the log lines instead of generating a new one.
  
- **Formatting**: When a hash format is provided to the logger, it will output logs in JSON format, provided a JSON library is available.

## Endpoint Example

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
