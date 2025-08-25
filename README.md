# README

See https://daisyui.com/docs/install/rails/.

```
rails new daisyui-rails-8-example
cd daisyui-rails-8-example
./bin/bundle add tailwindcss-rails
./bin/rails tailwindcss:install
npm init -y
npm install daisyui@latest
```

```ruby
# app/assets/tailwind/application.css
@import "tailwindcss" source(none);
@source "../../../public/*.html";
@source "../../../app/helpers/**/*.rb";
@source "../../../app/javascript/**/*.js";
@source "../../../app/views/**/*";

@plugin "daisyui";
```

```ruby
# app/controllers/pages_controller.rb
class PagesController < ApplicationController
  def home
  end
end
```

```ruby
# config/routes.rb
Rails.application.routes.draw do
  root to: 'pages#home'
end
```

```html
<!-- app/views/pages/home.html.erb -->
<button class="btn btn-primary">Hello daisyUI!</button>
```
