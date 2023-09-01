# Rack-App Media Server Controller

The provided example introduces a `MediaServerController` for the `Rack::App` framework, focusing on serving static files and assets.

## Serving Files From A Path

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

### Specifying the mounting path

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


## Static Endpoints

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
