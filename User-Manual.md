## **Reminder**

1. For Demonstration purpose, please create one user account at YummY.
2. User validating token is only good for 2 hours, so you will be logged out after the token expires.
3. Currently, updating the user profile API does not work.  
In order to test **recommendation(Restaurants Tab)** make sure to login using the pre-registered account given below :  
**Email** : leroy1@gmail.com  
**Password** : thanh1

## **Deployed website**

YummY application is up and running : [https://yummy-web.herokuapp.com/](https://yummy-web.herokuapp.com/) 

## **Get a Local Copy Guide**

1. Instal latest npm version
  ```sh
  npm install npm@latest -g
  ```
2. Set up the [Python development environment](https://developer.mozilla.org/en-US/docs/Learn/Server-side/Django/development_environment). We recommend using a Python virtual environment.

3. Clone the repo
   ```sh
   git clone https://github.com/cs130-w21/7.git
   ```
4. Go to backend directory and run the server
    ```sh
    cd backend
    virtualenv env                      // create and start a virtual environment
    . env/bin/activate                  // activate the virtual environment
    pip3 install -r requirements.txt    // Install the project dependencies
    pip3 install -r requirements.txt --user // optional: MacOS users
    python3 manage.py migrate
    python3 manage.py createsuperuser    // optional: create admin account
    python3 manage.py makemigrations yummy 
    python3 manage.py migrate           // run migrate again
    python3 manage.py runserver         // start the development server on localhost:8000
    ```
5. Go to frontend directory, install NPM packages and run the frontend.
   ```sh
   cd frontend
   npm install                  // Install the React dependencies
   npm start                    // open localhost:3000 browser to deploy the application
   ```

## Deployment Guide

- For compile, test, packaging, we do that automatically every time a Pull Request is created. You can use the command `git push origin <your-branch>` to create a PR to trigger the build automatically.

- If you prefer to trigger the build manually, you can access [Group 7 Travis CI](https://travis-ci.com/github/cs130-w21/7). Then select `Trigger Build`.

![trigger_manual](https://github.com/cs130-w21/7/blob/master/images/trigger-manual.png)

- There will be a pop-up that lets you choose `Branch`, `Commit Message`, and `Custom Config`. Once set, press `Trigger custom build` to start the build.

![trigger_popup](https://github.com/cs130-w21/7/blob/master/images/trigger-manual.png)

- If done correctly, the builds will successfully start.

![builds](https://github.com/cs130-w21/7/blob/master/images/builds-start.png)

- Once the Pull request has passed all the tests and merged to master, the deployment happens automatically.

![deployment](https://github.com/cs130-w21/7/blob/master/images/deployment.PNG)


## **User Manual**

### Procedure 1: Create an User Account:

1. Go to [https://yummy-web.herokuapp.com/](https://yummy-web.herokuapp.com/)  

![https://github.com/cs130-w21/7/blob/master/images/MainPage1.png](https://github.com/cs130-w21/7/blob/master/images/MainPage1.png)  

2. Click on **LOG IN** button.  
This will lead you to log in page.

![https://github.com/cs130-w21/7/blob/master/images/LogInPage1.png](https://github.com/cs130-w21/7/blob/master/images/LogInPage1.png)  

2-1. If you don't have an account, click on **SIGN UP** button  
This will lead you to sign up page. Fill in the information and hit enter or click **SIGN UP** button.  

![https://github.com/cs130-w21/7/blob/master/images/SignUpPage.png](https://github.com/cs130-w21/7/blob/master/images/SignUpPage.png)  

2-2. If you have an account, type registered email and password and hit enter or click **LOG IN** button 

![https://github.com/cs130-w21/7/blob/master/images/LogInPage2.png](https://github.com/cs130-w21/7/blob/master/images/LogInPage2.png)

3. You are now logged in!  

![https://github.com/cs130-w21/7/blob/master/images/MainPage2.png](https://github.com/cs130-w21/7/blob/master/images/MainPage2.png)

### Procedure 2: Create your personal habits and preferences:
1. Click on **Profile** tab
You will be able to update profile details and create preferences and eating habits.  

![https://github.com/cs130-w21/7/blob/master/images/ProfilePage1.png](https://github.com/cs130-w21/7/blob/master/images/ProfilePage1.png)

![https://github.com/cs130-w21/7/blob/master/images/ProfilePage2.png](https://github.com/cs130-w21/7/blob/master/images/ProfilePage2.png)

There is also an **Account Security** button where you can reset your password.  

![https://github.com/cs130-w21/7/blob/master/images/ProfilePage3.png](https://github.com/cs130-w21/7/blob/master/images/ProfilePage3.png)

### Procedure 3: Find out what YummY recommends based on your habits and preferences :

1. Click on **Restaurants** tab  
1-1. If you have skipped **Procedure 2**, you won't be able to get recommendations.  

![https://github.com/cs130-w21/7/blob/master/images/Restaurants1.png](https://github.com/cs130-w21/7/blob/master/images/Restaurants1.png)

1-2. If you have set your preferences, YummY will recommend restaurants based on your data.  
Make sure to login using the pre-registered account given below :  
**Email** : leroy1@gmail.com  
**Password** : thanh1  

![https://github.com/cs130-w21/7/blob/master/images/Restaurants2.png](https://github.com/cs130-w21/7/blob/master/images/Restaurants2.png)

2. If you click on any of recommended restaurants, you will be forward to **Create Event Page** with restaurant information.  
Detail explanation on events will be in **Procedure 4** below.

### Procedure 4: Create/Join/Leave events :

1. Click on **Events** tab.  
In this page, there will be two lists of event cards: one for the events that you are in, and one for all the other events.  
You currently have no events in **Your Events**  

![https://github.com/cs130-w21/7/blob/master/images/EventPage1.png](https://github.com/cs130-w21/7/blob/master/images/EventPage1.png)

2. You can create an event by clicking the **CREATE AN EVENT** button.  
This will lead you to event creating page. Fill in the information of your event and click **CREATE EVENT** button.  

![https://github.com/cs130-w21/7/blob/master/images/CreateEventPage.png](https://github.com/cs130-w21/7/blob/master/images/CreateEventPage.png)

You will see that the event that you have created is now listed on **Your Events**:

![https://github.com/cs130-w21/7/blob/master/images/EventPage2.png](https://github.com/cs130-w21/7/blob/master/images/EventPage2.png)

3. If you click on the event card, it will forward you to the page with selected event details.  

3-1. If you select the event from **All other events**, you will be forwarded to the event details page with **JOIN THIS EVENT** button.  

![https://github.com/cs130-w21/7/blob/master/images/EventDetailPage2.png](https://github.com/cs130-w21/7/blob/master/images/EventDetailPage2.png)


You can click on **JOIN THIS EVENT** button to join the event.  
You will see that you have joined the event  

![https://github.com/cs130-w21/7/blob/master/images/EventPage3.png](https://github.com/cs130-w21/7/blob/master/images/EventPage3.png)

3-2 If you select the event from **Your Events**, you will be forwarded to the event details page with **LEAVE THIS EVENT** button.  

![https://github.com/cs130-w21/7/blob/master/images/EventDetailPage1.png](https://github.com/cs130-w21/7/blob/master/images/EventDetailPage1.png)

You can click on **LEAVE THIS EVENT** button to leave the event.  
You will see that you have left the event  

![https://github.com/cs130-w21/7/blob/master/images/EventPage4.png](https://github.com/cs130-w21/7/blob/master/images/EventPage4.png)

### Procedure 5: Setting Page :
1. Click on the Profile button on the NavBar.

2. Then, you will see your profile's information.
![https://github.com/cs130-w21/7/blob/master/images/setting_page_profile.PNG](https://github.com/cs130-w21/7/blob/master/images/setting_page_profile.PNG)

3. If you need to change your profile's information like your name, your age, or your preferences (cuisines, food type), you just need to update your information in the input fields and click the **update changes** button. You will see the **Successfully updated profile** if your profile is successfully updated.
![https://github.com/cs130-w21/7/blob/master/images/setting_page_profile1.PNG](https://github.com/cs130-w21/7/blob/master/images/setting_page_profile1.PNG)

4. Moreover, you can change your password, click on the **account security tab**. We only handle the password changes (if you want to update your email or username, you need to contact us).
![https://github.com/cs130-w21/7/blob/master/images/setting_page_accountsecurity.PNG](https://github.com/cs130-w21/7/blob/master/images/setting_page_accountsecurity.PNG)

5. If you input wrong the current password, it won't allow you to update your password.
![https://github.com/cs130-w21/7/blob/master/images/setting_page_accountsecurity1.PNG](https://github.com/cs130-w21/7/blob/master/images/setting_page_accountsecurity1.PNG)

6. If you input the correct password, then the password is updated successfully. 
![https://github.com/cs130-w21/7/blob/master/images/setting_page_accountsecurity2.PNG](https://github.com/cs130-w21/7/blob/master/images/setting_page_accountsecurity2.PNG)