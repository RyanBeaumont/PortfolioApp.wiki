# RSpec
## Setup
1. Add rspec-rails to your Gemfile:
```Ruby
group :development, :test do
     gem 'rspec-rails', '~> 6.0.0'
```
2. Run `bundle install`
3. Generate boilerplate config with `rails generate rspec:install`
4. Generate a student_spec.rb file to run tests with `rails generate rspec:request student`

## Adding Tests
The generated rails file should look like this:
```Ruby
require 'rails_helper'

RSpec.describe "Students", type: :request do
  describe "GET /students" do
    it "works! (now write some real specs)" do
      get students_path
      expect(response).to have_http_status(200)
    end
  end
end
```

### Add more tests within the original RSpec code block
For example, this test checks of the create action successfully creates a new student when valid parrameters are provided. The valid attributes are defined using `let`
```Ruby
describe "POST /students" do
    let(:valid_attributes) { { first_name: "Jane", last_name: "Doe", major: "Computer Science BS", graduation_date: "2024-05-15" } }
    it "creates a new Student" do
      expect {
        post students_path, params: { student: valid_attributes }
      }.to change(Student, :count).by(1)
    end
end
```

## Run The Tests
Run your tests with `rspec` in your terminal
