# Create module

This guide shows how to create your own engine (or so-called module) to extend the functionality of OptimaCMS.

This module will add some pages to the CMS admin area.
In this simple example, the engine will add news.

## Generate engine

```ruby
rails plugin new cms_module_news --dummy-path=spec/dummy --mountable
```

## Routes

```ruby
# /engine/config/routes.rb

CmsModuleNews::Engine.routes do
  scope '/cmsadmin' do
    scope module: 'admin', as: 'admin' do
      resources :news
    end
  end
end

```

## Controllers


Create necessary controllers and views in engine

```
# app/controllers/admin/news_controller.rb

class CmsModuleNews::Admin::NewsController < Optimacms::Admin::AdminBaseController
  def index
    # your code
  end

  # your code here
end

