# Rails Routes
## Setup
Define your routes in the `config/routes.rb` file. 
This file is your "map", connecting HTTP requests to controller actions.
  
```ruby
Rails.application.routes.draw do
    resources :students
end
```

In addition to the default RESTful routes, you can add custom routes:
```ruby
Rails.application.routes.draw do
  resources :students do
    member do
      get 'profile'
    end
    
    collection do
      get 'graduated'
    end
  end
end
```
* `member` routes: add a route for actions like GET /students/:id/profile.
* `collection` routes: add a route for actions like GET /students/graduated.