# Rack-App Beginner's Guide 🌱

Welcome to the world of Rack-App! You're in the right place if you're new to this framework. 
This guide will walk you through the basics of setting up and building your first Rack-App application.

## What is Rack-App?

Rack-App is a lightweight web framework designed to simplify web development. With its modular approach, you can build everything from simple web pages to complex web applications.

## Prerequisites

Before diving in, make sure you have:

- Basic knowledge of Ruby programming.
- Ruby installed on your machine.
- Familiarity with web development concepts.

## Step-by-Step Guide

### 1. Installation

To get started, you'll need to install the Rack-App gem:

```bash
gem install rack-app
```

### 2. Creating Your First App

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

### 3. Running Your App

To run your app, navigate to the directory containing `config.ru` in your terminal and execute:

```bash
bundle exec rackup
```

Your app should now be running at `http://localhost:9292`. Open this URL in your browser and see the message 'Hello, Rack-App!'.
> The port may vary based on the chosen web server and your local environment variable settings.

### 4. Exploring Further

Now that you have a basic app up and running, you can explore more features:

- **Defining More Endpoints**: Add more routes using methods like `get`, `post`, `put`, and `delete`.
- **Using Parameters**: Capture dynamic segments in your URL using `:param_name` in your route definition.
- **Middleware**: Enhance your app's functionality using middleware.

### 5. Dive Deeper

As you become more comfortable with the basics, you can delve into more advanced topics:

- **Extensions**: Enhance your app's capabilities using Rack-App extensions.
- **Authentication**: Secure your app using authentication mechanisms like Basic Auth or Escher.
- **Streaming & Payloads**: Learn how to efficiently handle streaming and large payloads.

You should be able to find examples for all of them on the rack-app Wiki.

## Wrapping Up

Congratulations on building your first Rack-App application! 
As you continue your journey, remember that the Rack-App community is here to support you.
If you are stuck, just open an issue with the `help-wanted` tag.
Don't hesitate to seek help; share your projects!

Happy coding! 🎉