PLAN FOR TEST DRIVEN DEVELOPMENT
Unit testing as iteration one is developed. Continuous testing as methods are created in the program'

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