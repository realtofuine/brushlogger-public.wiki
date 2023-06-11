# Step 1: Creating an account

|Image|Instructions|
|-----|---|
|<img src="begin_screen.png" alt="Begin Screen" >|After installing the app from the Google Play Store, open it and click on the "Begin" button.|
|<img src="create_account.png" alt="Create Account Screen" >|Click the "Create Account" button to create a new account.|
|<img src="creating.png" alt="Creating" >|Enter a username, email address and password. <b>You must verify your email address before being able to use the app, so enter your own email address. </b><u>Password must be at least 6 characters.</u>|

# Step 2: Verifying email
|Image|Instructions|
|-----|---|
|<img src="verifying.png" alt="Verifying" >|Verify your account by clicking on the green "Verify Now" button. Then, go to your email and click the link to verify. Make sure to check your <u>spam or junk folders</u> if you do not see the email!|
|<img src="sign_out.png" alt="Verifying" >|Once you have verified your email, log out of the app by clicking on the three dots in the top right corner and then "Sign Out".|

# Step 3: Logging in
|Image|Instructions|
|-----|---|
|<img src="create_account.png" alt="Verifying" >|To login, click on the "Begin" button again and then enter your email and password. If you have forgotten your password, simply click on the "Forgot Password" button and enter your email. Then, check your email and click on the link to set a new password.|
|<img src="home_screen.png" alt="Verifying" >|Once you have logged in, you should see that the "Verify Now" button has gone (if you have already verified your email). You also now have access to all the features in the app, as seen in the bottom navigation bar.|

# Step 4: Adding brush data manually
|Image|Instructions|
|-----|---|
|<img src="create_account.png" alt="Verifying" >|To add brushing data manually, simply click the "Start Timer" button when you begin brushing and the "Stop Timer" button when you stop brushing. You will notice that text appears each time you click one of the buttons - these are the logged start and stop times. <b>Remember to click the "Save" button once done.</b>|
|<img src="success.png" alt="Verifying" >|When you click save, wait for the small "Success!" message to appear. This indicates that your brushing time has been saved.|

# Step 5: Accessing and viewing data
|Image|Instructions|
|-----|---|
|<img src="data_testing.png" alt="Verifying" >|To see your brushing log and past brushing data, click on the "Data" button in the bottom navigation bar. As more brushes are logged, they will appear on this screen.|
|<img src="sorting.png" alt="Verifying" >|To sort data, click on the 3 horizontal lines icon in the top right and select which option you would like.|
|<img src="delete_one.png" alt="Verifying" >|To delete a record, long press (press and hold) on any one of the items and click "Yes" in the delete brush confirmation popup.|
|<img src="delete_all_data.png" alt="Verifying" >|To delete all your past brushing entries at once, click on the trash icon in the top right corner and click "Confirm" in the delete all data confirmation popup.|

# Step 6: Changing Profile Settings
|Image|Instructions|
|-----|---|
|<img src="profile_testing.png" alt="Verifying" >|To change your profile settings, click on the "Profile" button in the bottom navigation bar.|
|<img src="settings_changed.png" alt="Verifying">|To add options for recording flossing and using mouthwash, click on the sliders and <b>click save once done</b>. You will be returned to the brush logging screen once the save button is clicked.|

# Step 7: Downloading the smartwatch app and logging in
|Image|Instructions|
|-----|---|
|<img src="watch_download.jpg" alt="Verifying">|The smartwatch app can be found on the Google Play Store on Android. Click the down arrow next to the green "Install" button and select the box corresponding to your watch. In the image shown, my watch is called "Samsung SM-R870".|
|<img src="watch_begin.png" alt="Verifying">|Once installed, click the "Begin" button on your watch to enter the app.|
|<img src="watch_login.png" alt="Verifying">|On the login screen, enter your email and password to login to the app. The app will display a loading animation while you login. Please wait for the loading to complete.|
|<img src="watch_main.png" alt="Verifying">|On the main screen, you can record brushing manually by clicking the start time button. After clicking "Start Timer", the button will change to read "Stop Timer". Once you click the "Stop Timer" button, <b>click save</b>.|
# Step 8: Calibrating brush data
<b><u>Before you use the auto recording brush service, you must calibrate the watch.</u></b> To do this, follow the following steps.
|Image|Instructions|
|-----|---|
|<img src="watch_main.png" alt="Verifying">|Click the "Auto Detect Service" button to get to the auto detect service main screen.|
|<img src="acitivity_permission.png" alt="Verifying">|The app will request to access physical activity. For the app to recognize your brushing automatically, you must click "Allow".|
|<img src="calibrate_screen.png" alt="Verifying">|Click the "Calibrate Data" button. <b>BEFORE YOU DO THIS, PLEASE BE READY TO BRUSH. You must begin brushing immediately after clicking the button.</b> Make sure that after you click the button, the text on the button reads "Stop Calibration". <u>If the text does not read "Stop Calibration", wait!</u> This might take around 30 seconds, so be patient.|
|<img src="stop_calibrate.png" alt="Verifying">|Immediately after you have finished brushing for <b>at least 2 minutes</b>, click the "Stop Calibration" button. <u>Do not click the "Start Calibration" button again until you follow the next steps or else the calibration data you have just recorded will be erased and overwritten!</u>|
|<img src="calibrate_phone_profile.png" alt="Verifying">|Now that you have clicked the "Stop Calibration" button, head back over to your phone, go over to the "Profile" page and click the "Calibrate Auto Recording Sensor" button.|
|<img src="load_runs.png" alt="Verifying">|Click on the "Load Run 1" button and wait until there is text underneath with Standard Deviation and Net Change values. If it says "NaN" for either standard deviation or net change, click the clear button and then Load Run 1 again. If this does not work, repeat the calibration process on your watch and try this again.|
|<img src="all_loaded.png" alt="Verifying">|(Ignore the NaN in the screenshot, it is simply for demonstration purposes. Your data should <u>NOT</u> have NaN in any of the values!)<br><br>Repeat calibration on your watch and loading the runs on your phone 2 more times. For each run, click "Load Run 2" and then "Load Run 3". <b>DO NOT CLICK "CLEAR" ON ANY OF THE RUNS UNLESS YOU ARE SURE THAT YOU WANT TO DELETE THE DATA FROM THAT RUN!</b> Again, remember to only start brushing when the "Calibrate Data" button on your watch says "Stop Calibration".<br><br>I know it may seem tedious brushing 3 times, but this process only needs to be done once and is very accurate when done 3 times.|
|<img src="calculate_saved.png" alt="Verifying">|Once all 3 runs have been loaded, click the "Calculate" button. Once done, it will return you to the main brush recording screen and show a "Saved Successfully" message.|

# Step 9: Starting brush detection service
|Image|Instructions|
|-----|---|
|<img src="watch_main.png" alt="Verifying">|Now that you have completed calibration, you can begin the auto recording service on you watch. First, click on the "Auto Detect" Service" button.|
|<img src="service_started.png" alt="Verifying"><br><img src="brushservice_active.png" alt="Verifying">|Next, click on the "Start Service" button. You will receive a notification that the Brush Logging Service is active. <b>If this notification does not appear, the service has failed to start and you can report a bug on the Github issues page.</b> <u>The service only starts checking for brushing times 30 seconds after the service is started.</u><br><br>Now, whenever you brush, a notification should appear letting you know that it believes you are currently brushing. If this is not the case, simply click the "I am not brushing" button on the notification and it will not save that time as a brushing time.|

    Thank you for using the app and I hope that you enjoy!
    
                         - Tofuine, the Developer