# Table of Contents
1. [Adding Profile Picture to Student](#Adding-profile-picture-to-student)


## Adding Profile Picture to Student
### Install rails active storage:
`rails active_storage:install`

### Run the database migrations:
`rails db:migrate`

### Modify the student _model_
```ruby
class Student < ApplicationRecord
  has_one_attached :profile_picture

```

### Modify the form _view_
```ruby
<div class="field">
    <%= form.label :profile_picture %>
    <%= form.file_field :profile_picture %>
</div>
```

### Modify the student _view_
```ruby
<% if student.profile_picture.attached? %>
  <%= image_tag student.profile_picture, size: "150x150" %>
<% else %>
  <p>No profile picture uploaded.</p>
<% end %>
```

### Modify the student _controller_
```ruby
def student_params
  params.require(:student).permit(:name, :school_email, :major, :minor, :graduation_date, :profile_picture)
end
```

