# Worker Extension

The provided example introduces the worker extension for the `Rack::App` framework. This extension allows for asynchronous processing of tasks, leveraging RabbitMQ as a message broker.

### Overview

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