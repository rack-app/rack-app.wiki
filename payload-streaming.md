The example demonstrates handling streaming payloads in a `Rack::App` application. Streaming payloads are helpful when dealing with large amounts of incoming data that should be processed in chunks rather than loading the entire payload into memory.

### Overview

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
