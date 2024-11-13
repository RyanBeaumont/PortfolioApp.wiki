# Updating Views (MO6 Amanuel Ababiya)

## 1. Update `views/students/show.html.erb`

Modify `student/show.html.erb` to display all the projects associated with a student and provide navigation links:


```
<% @student.projects.each do |project| %>
  <li>
    <%= link_to project.title, student_projects_path(@student, project) %> <br>
  </li>
<%end%>

<div>
  <%= link_to "Add project", new_student_projects_path(@student) %>
  <%= link_to "Edit this student", edit_student_path(@student) %> 
  <%= link_to "Back to students", students_path %>

  <%= button_to "Destroy this student", @student, method: :delete %>
</div>

```