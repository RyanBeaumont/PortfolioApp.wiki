# Search Function

Create a _search_form.html.erb

## In _search_form.html.erb

Actual Search
```html
<div>
     <%=form.label :major, "Select Major", class: "form-label" %>
     <%=form.select :major, options_for_select(Student::VALID_MAJORS), {prompt: "Select a Major"}, name:'search[major]', class: "form-control" %>
</div>
```
Search Button
```html
<div>
     <%=form.submit "Search", class: "btn btn-primary" %>
</div>
```
Show all button (Courtesy of Aman)
```html
<div>
     <%= link_to "Show All",students_path(show_all: true), method: :get, class: "btn btn-secondary" %>
</div>

```

## In students_controller.rb within def index

Show students based on params:
```ruby
Rails.logger.info "Params: #{params.inspect}"

    @search_params = params[:search] || {}
    @students = Student.all

    Rails.logger.info "Search Params: #{@search_params.inspect}"
```

Hide students from view when no major selected, or use show all ('Show All' figured out by Aman): 
```ruby
if params[:show_all] == "true"
    @students = Student.all
elsif @search_params[:major].present?
    @students = @students.where(major: @search_params[:major])
else
    @students = Student.none
```

