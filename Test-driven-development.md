# PLAN FOR TEST DRIVEN DEVELOPMENT
Test cases to be implemented for iterations. Created by Product owner.

# TEST CASES:

## Title: LOGIN ABILITY
### Sub Title: - Correct user login (resident)

Description: To test if a resident can sign in with correct details

Test Steps:
1. Ensure resident has Username
2. Ensure resident has Password
3. See if a resident can be taken to homepage
4. Completed

Expected results
--> Resident should be granted access with correct login details

### Sub Title: - Correct user login (admin)

Description: Test if an admin can log in using their login credentials

Test Steps:
1. Ensure admin has Username
2. Ensure admin has password
3. See if admin can be taken to list of made requests
4. completed

Expected Results
-->Admin should be granted access with correct details and be taken to a list of requests made by residents

### Sub Title: - Incorrect login information

Description: Test whether an incorrect login information supplied denies access

Test Steps:
1. Specify incorrect username and password for a user
2. Input details and record outcome of command
3. completed

Expected Results
-->User should be prompted with a warning for incorrect details.




## Title: EMERGENCY REQUEST

### Sub Title: - Test resident can make emergency request

Description: Emergency request button should inform user they have made request, submit request to nurse and button be made available on every screen.

Test Steps:
1. Click emergency request button on every form
2. Check if a messagebox displays when button clicked
3. Check if request is made available to nurse
4. Check button displays on every form
5. Completed

Expected Outcome
-->The resident should be prompted with message whenever clicking button. Request should also display for admin login.

## Title: TEST FOOD/DRINK REQUEST

### Sub Title: - Test user can see options for cold, hot and warm breakfast

Description: 