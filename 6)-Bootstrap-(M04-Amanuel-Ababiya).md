# Bootstrap (M04 Amanuel Ababiya)

## Add a NavBar

### [Link to Bootstrap NavBar Docs](https://getbootstrap.com/docs/5.3/components/navbar/)

In the ```layout/application.html.erb``` file add bootstrap code in the body tag

For example, example code from bootstrap doc that will give a nav bar with a logo. 

<img width="900" height="500" alt="navbar" src="https://github.com/user-attachments/assets/a0323b6e-114a-4d4c-a04d-92c16217c835">

### To add custom  Logo  

* First Add Logo to ```images folder```

<img width="347" alt="Screenshot 2024-10-11 at 8 14 55 AM" src="https://github.com/user-attachments/assets/99fcd245-2c21-4473-a298-1633dcadf54c">

* Add image tag in application.html.erb in the ```<a> ``` tag

<img width="989" alt="Screenshot 2024-10-11 at 8 19 00 AM" src="https://github.com/user-attachments/assets/c8267c66-e6e3-4411-8012-e2d116d058bc">

## Home button and Dropdown menu
* nav bar updated code with drop down menu

``` 
    <nav class="navbar navbar-expand-lg bg-body-tertiary">
      <div class="container-fluid">
        <a class="navbar-brand" href="#">
          <%= image_tag "msudenver_logo.png", alt: "Logo", width: "230", height:"38"%>
        </a>
        <button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target="#navbarSupportedContent" aria-controls="navbarSupportedContent" aria-expanded="false" aria-label="Toggle navigation">
          <span class="navbar-toggler-icon"></span>
        </button>

        <div class="collapse navbar-collapse" id="navbarSupportedContent">
          <ul class="navbar-nav me-auto mb-2 mb-lg-0">
            <li class="nav-item">
              <a class="nav-link active" aria-current="page" href="#">Home</a>
            </li>

            <li class="nav-item dropdown">
              <a class="nav-link active dropdown-toggle" href="#" role="button" data-bs-toggle="dropdown" aria-expanded="false">Account</a>
              <ul class="dropdown-menu">
                <li><a class="dropdown-item" href="#">Sign in</a></li>
                <li><a class="dropdown-item" href="#">Sign out</a></li>
              </ul>
            </li>
          </ul>
        </div>
      </div>
  </nav>

```

### Dropdown Menu

* If dropdown Menu is not working, Include Bootstrap JavaScript via CDN at the bottom of the ```<body>``` tag
``` 
  <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/js/bootstrap.bundle.min.js"></script>
```
<img width="900" height="190" alt="Screenshot 2024-10-11 at 8 20 46 AM" src="https://github.com/user-attachments/assets/3008b2b1-d680-451e-83db-bd5947c75510">


## Table


### [Link to Bootstrap table Docs](https://getbootstrap.com/docs/5.3/content/tables/)

<img width="700" alt="Screenshot 2024-10-19 at 12 33 51 PM" src="https://github.com/user-attachments/assets/ef725207-bbe1-4a1d-8381-dc04f06f0a65">

* Add bootstrap code In the ```search_form.html.erb``` file

Below is the modified bootstrap code

```
<h3>Search Results:</h3>
<table class="table table-striped table-hover">
    
  <thead>
    <tr>
      <th>First Name</th>
      <th>Last Name</th>
      <th>Major</th>
      <th>Graduation Date</th>
      <th colspan="3">Actions</th>
    </tr>
  </thead>
    <% @students.each do |student| %>
      <tr>
        <td><%= student.first_name %></td>
        <td><%= student.last_name %></td>
        <td><%= student.major %></td>
        <td><%= student.expected_graduation_date.strftime("%b %d, %Y") if student.expected_graduation_date %></td>
        <td><%= link_to 'Show', student, class: 'btn btn-info btn-sm' %></td>
        <td><%= link_to 'Edit', edit_student_path(student), class: 'btn btn-warning btn-sm' %></td>
        <td><%= button_to 'Delete', student, method: :delete, data: { confirm: 'Are you sure?' },class: 'btn btn-danger btn-sm' %></td>
      </tr>
    <% end %>
  </tbody>
</table>

```

* After that Add an if condition to show an alert 

This code will display the message "No students found" if the @students variable is empty. Otherwise, it will not display anything.

```
<% if @students.empty? %>
  <p class="alert alert-warning">No students found</p>
<% end %>
```






