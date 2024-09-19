### Rails Command Reference

(after calling docker:attach, CD into your project if there is one. type exit to exit docker container)

`rails new <app_name>` Create Blank Project Folder

cd <app_name> Go into folder

`rails s -b 0.0.0.0`   Run the App (ctrl+c to quit)

# Create a Student model

`rails generate scaffold Student name:string, date:date, etc...`  Create the Student class with all data fields

`rails destroy scaffold Student`   Destroy the student class and its database

`rails db:migrate`   Apply changes to database model and create DB Schema

`rails db:truncate_all`   Delete all data without destroying database

`rails db:rollback`    Remove most recent changes to database


# Rails Testing
Add tests to test/models/student_test.rb

`rails test test/models/student_test.rb`   Test the student class

`rails test test/models`   Test all models

example test:
```test "Should raise error saving student without first name" do```
    ```assert_raises ActiveRecord::RecordInvalid do```
      ```Student.create!(last_name:"Bork",school_email:"b@msudenver.edu",major:"BS")```
    ```end```
  ```end```

Define existing data in fixtures/students.yml

# Rails validation
Add validators to models/student.rb
example:
`validates :school_email, presence:true, uniqueness:true`
`validate :acceptable_image`

    `def acceptable_image`
        `return unless avatar.attached?`
      
        `unless avatar.blob.byte_size <= 1.megabyte`
          `errors.add(:avatar, "is too big")`
        `end`
      
        `acceptable_types = ["image/jpeg", "image/png"]`
        `unless acceptable_types.include?(avatar.content_type)`
          `errors.add(:avatar, "must be a JPEG or PNG")`
        `end`
    `end`


