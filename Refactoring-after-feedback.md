After completing, submitting and receiving feedback for the project, I made some changes:

## One
### Issue
Originally the post '\invest' route made a call to the 'confirmation.erb' view. 

This is bad practice; even though it made a call to the confirmation.erb view, the address bar contents (URL) remained the same (http://localhost:9292/invest), so if you refreshed the browser, a duplicate investment would be made.

### Solution
To get over this issue I:
- enabled sessions (enable :sessions)
- In the post '/invest' route, captured the campaign_name and amount parameter values and stored them in session variables.
- Created a get '/confirmation' route and assigned the session variables to instance variables.
- Modified the 'confirmation.erb' file to read the instance variables.
- Finally, to aid security, I reset the session variables to nil.

## Two
### Issue
Originally, the code used to populate the databases (in db/migrate dir) didn't adhere to DRY principles; with code repeated in the 'setup_test_database.rb' (in the spec dir). In addition, one of the db/migrate (03_create_and_populate_tables.rb) file had a class with a method that created AND populated database tables, breaking the SRP (single responsibility principle) 

### Solution
I refactored the db/migrate files, splitting the function in the '03_create_and_populate_tables.rb' file into 2 different files:
- 03_create_tables.rb
- 04_populate_tables.rb
 
In addition I created 2 modules (CampaignDetails & InvestmentDetails), which contained arrays of values used to populate the 'campaigns' and 'investments' tables; the modules were held in the files below:
- campaign_array.rb
- investment_array.rb

Furthermore, I refactored the 'setup_test_database' file, to use the newly modified/created functions in the '03_create_tables.rb' and '04_populate_tables.rb' files.

## Three
### Issue
The tests in the original application, although providing 100% code coverage, didn't fully test if the pages rendered correctly, for instance, the feature tests verified if the page contained many of the expected values for a selection of the campaigns, however, it didn't check if the specific page elements contained the exact expected values.

### Solution
I modified the features tests in 2 main areas:
- 1: Verified that the relevant page css elements contained the exact expected values.
- 2: Use a 'each do' loop to iterate though each campaign 'li' element and validate it contained the relevant array value (the 'CAMPAIGN_ARRAY' array held in the 'CampaignDetails' module).

The Campaign class tests were also modified - validating the page elements contained the expected values (expected values held in the CAMPAIGN_ARRAY array).
 
Using the arrays in the modules for both populating the database (solution to Issue Two), and in the aforementioned tests makes the code cleaner as well as easier to test the exact expected values.   