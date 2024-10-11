# Search Function

## In students_controller.rb within def index

Show students based on params:
```ruby
Rails.logger.info "Params: #{params.inspect}"

    @search_params = params[:search] || {}
    @students = Student.all

    Rails.logger.info "Search Params: #{@search_params.inspect}"
```

Hide students from view when no major selected: 
```ruby
if @search_params[:major].present?
    @students = @students.where(major: @search_params[:major])
else
    @students = Student.none
```