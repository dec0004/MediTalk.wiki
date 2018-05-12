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

### Sub Title: - Test resident can see options for cold, hot and warm breakfast and make a choice

Description: A user should be able to see different options for cold warm and hot depending on what they select

Test Steps:
1. Click options for cold, warm then hot
2. Analyse whether options change for each option
3. Choose an option
4. See if a messagebox shows to confirm choice
5. See if request list is updated with choice
6. Completed

Expected Outcome
--> A user should be able to make a choice and have it recorded. View the outcome.

### Sub Title: - Test resident can see options for cold, hot and warm lunch and make a choice

Description: A user should be able to see different options for cold warm and hot depending on what they select

Test Steps:
1. Click options for cold, warm then hot
2. Analyse whether options change for each option
3. Choose an option
4. See if a messagebox shows to confirm choice
5. See if request list is updated with choice
6. Completed

Expected Outcome
--> A user should be able to make a choice and have it recorded. View the outcome.

### Sub Title: - Test resident can see options for Dinner and make a choice

Description: A user should be able to see options dynamically update to choose from

Test Steps:
1. Analyse whether options exist for dinner.
3. Choose an option
4. See if a messagebox shows to confirm choice
5. See if request list is updated with choice
6. Completed

Expected Outcome
--> A user should be able to make a choice and have it recorded. View the outcome.

### Sub Title: - Test resident can see options hot and cold drinks.

Description: A user should be able to see different options for cold and hot depending on what they select

Test Steps:
1. Click options for cold then hot
2. Analyse whether options change for each option
3. Choose an option
4. See if a messagebox shows to confirm choice
5. See if request list is updated with choice
6. Completed

Expected Outcome
--> A user should be able to make a choice and have it recorded. View the outcome.



## Title: Shower choice

### Sub Title: - Test if a resident can make an option for a bath and a shower and record what time they want it

Test Steps:
1. Click one option
2. Choose a time
3. See if messagebox confirms option chosen
4. See if Request list updated with bathing option
5. Check if time is also recorded
6. Repeat steps with other option
7. Completed

Expected Outcome
--> Depending on option chosen either bath or shower and time recorded, the chosen details should be output to request list


## Title: Using alarm feature

### Sub Title: - Test if residents can set alarms, view existing alarms and delete existing alarms

Test Steps:
1. Set an alarm
2. See if existing alarm updates
3. Delete existing alarm and see if it dissapears
4. Completed

Expected Outcome
--> Alarm feature should allow alarm setting, deleting and viewing all to work without fail


## Title: Request General Assistance

### Sub Title: - See if general assistance button works

Test Steps:
1. Ensure resident can click on button
2. See if messagebox pops up and confirms
3. View request table to see if updated correctly.
4. Completed

Expected Outcome
--> Request list should update if a resident requests assistance. Messagebox should also show up.

