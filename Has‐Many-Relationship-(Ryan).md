# How to create a Has-Many Database Relationship
## Step 1: generate the Scaffold

`rails generate scaffold Project title:string content:text`

`rails db:migrate`

## Step 2: Define the HAS_MANY relationship

app/models/student.rb `has_many :projects, dependent: :destroy`

app/models/project.rb `belongs_to :student`

## Step 3: Add logic to Controller

app/controllers/projects_controller.rb CHANGE to only allow
```
before_action :get_student
before_action :set_project, only: %i[ show edit update destroy ]

#...
private
    # Use callbacks to share common setup or constraints between actions.
    def set_project
      @project = @student.projects.find(params[:id])
    end

 # GET /projects/new
  def new
    @project = @student.projects.build
  end

  # POST /projects or /projects.json
  def create
    @project = @student.projects.build(project_params)

    # Only allow a list of trusted parameters through.
    def project_params
      params.require(:project).permit(:title, :description, :student_id)
    end

    def get_student
      @student = Student.find(params[:id])
    end
```

## Step 4: Modify Routes.RB
```
# Necessary Student routes and  portfolio routes
  resources :students, only: [:index, :show, :edit, :update, :destroy] do
    resource :portfolio, only: [:show, :edit, :update]  # Nesting portfolio under student
    resource :projects, only: [:index, :new, :create, :show, :edit, :update, :destroy] #nest project under student
  end
```

## Step 5: Add Projects list to app/views/students/show.rb
```
<% @student.projects.each do |project| %>
  <li>
    <%= link_to project.title, student_projects_path(@student, project) %> <br>
  </li>
<%end%>

<div>
  <%= link_to "New Project", new_student_projects_path(@student) %>
  <%= link_to "Edit this student", edit_student_path(@student) %> 
  <%= link_to "Back to students", students_path %>

  <%= button_to "Destroy this student", @student, method: :delete %>
</div>
```