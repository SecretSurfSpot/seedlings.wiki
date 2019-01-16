After completing, submitting and receiving feedback from the project, I made some changes:

## One
### Issue
1) Originally the post '\invest' route made a call to the 'confirmation.erb' view. 
This is bad practice; even though it made a call to the confirmation.erb view, the address bar contents (URL) remained the same (http://localhost:9292/invest), so if you refreshed the browser, a duplicate investment would be made.

### Solution
To get over this issue I:
- enabled sessions (enable :sessions)
- In the post '/invest' route, captured the campaign_name and amount parameter values and stored them in session variables.
- Created a get '/confirmation' route and assigned the session variables to instance variables.
- Modified the 'confirmation.erb' file to read the instance variables.
- Finally, to aid security, I reset the session variables to nil.



