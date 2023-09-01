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
