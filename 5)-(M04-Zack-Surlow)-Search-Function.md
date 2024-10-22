# Search Function (M04 Zack Surlow)
This section covers how to create the search function in the portfolio app.

## In student.rb
add a list of valid majors

```ruby
VALID_MAJORS = ["Computer Engineering BS", "Computer Information Systems BS",
        "Computer Science BS", "Cybersecurity Major", "Data Science and Machine Learning Major"]

validates :major, inclusion: {in: VALID_MAJORS, message: "%{value} is not a valid major"}
```

Create a _search_form.html.erb

## In _search_form.html.erb

Actual Search
```html
<div>
     <%=form.label :major, "Select Major", class: "form-label" %>
     <%=form.select :major, options_for_select(["Any Major"] + Student::VALID_MAJORS, 
     @search_params[:major]), {prompt: "Select a Major"}, name:'search[major]',
     class: "form-control" %>
</div>
```

Before or After selector:
```html
<div>
    <%=form.label :graduation_date, "Select Before or After the Graduation Date", class: "form-label" %>
    <%=form.select :graduation_date_compare, options_for_select([['Before', 'before'], ['After', 'after']]), 
    {prompt: "Select Before or After"}, name:'search[graduation_date_compare]',
    class: "form-control" %>
</div>
```
Date Selector:
```html
<div>
    <%=form.label :graduation_date, "Graduation Date", class: "form-label" %>
    <%=form.date_field :graduation_date, name:'search[graduation_date]',
    class: "form-control" %>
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

To add the student list table:

[Bootstrap-(M04-Amanuel-Ababiya) Table](https://github.com/RyanBeaumont/PortfolioApp/wiki/6%29-Bootstrap-%28M04-Amanuel-Ababiya%29#table)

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
    if @search_params[:major] == 'Any Major'
      @students = Student.all
    else
      @students = @students.where(major: @search_params[:major])
    end
end
```

Search by Graduation Date:

```ruby
if @search_params[:graduation_date].present? && @search_params[:graduation_date_compare].present?
   if @search_params[:graduation_date_compare] == 'before'
        @students = @students.where('graduation_date < ?', @search_params[:graduation_date])
   elsif @search_params[:graduation_date_compare] == 'after'
        @students = @students.where('graduation_date > ?', @search_params[:graduation_date])
   end
end
```

Show no students without searching:

```ruby
if @search_params[:major].blank? && @search_params[:graduation_date].blank?
   @students = Student.none
end
```

