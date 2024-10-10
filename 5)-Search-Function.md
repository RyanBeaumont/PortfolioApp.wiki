## In students_controller.rb within def index

Hide students from view: 
```ruby
if @search_params[:major].present?
      @students = @students.where(major: @search_params[:major])
   else
      @students = Student.none
```