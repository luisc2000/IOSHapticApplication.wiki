### Application Overview: 

* The goal of this project is to create an application that tests human responses to Haptics. This application will feature 

***

### Usage And Installation Instructions:
* **Xcode:**
The iOS Haptic App is run and created on Xcode and is coded in the iOS frontend language Swift. In order to run and continue working on the application, you must first have a Mac as iOS can only be developed on an Apple computer. Once you have your computer, head to the app store and download the application called Xcode. This will take a long time to download but once it's finished, your integrated development environment is ready to go! 

* **Connecting your AppleID:**
After you have downloaded Xcode, it is helpful to initially connect your AppleID. To do this, open a new Xcode Project and then select the type of project you want to create. For our purposes, it is most helpful to select an iOS app for iPhone. Then, in the top right corner of the navigation bar select Xcode and then Preferences from the dropdown menu. After that, click accounts and then the plus to add an account. That will allow you to add in your Apple ID and enter your password. Now, you have successfully added your apple ID.

* **Creating your GitHub Account:**
In order to create your GitHub account, navigate to this [github.com](https://github.com/). Then select create an account and follow the instructions in order to fill out your profile. GitHub is an essential part of the process of setting up your coding environment. GitHub is known as an excellent software that development teams use for version control and software development. There are a lot of key terms and functions to using Github and you can find a good guide for beginners [here](https://github.com/git-guides).

* **Connecting your GitHub:**
Connecting your GitHub account is very similar to connecting your AppleID. Open your Xcode Project and select Xcode from the top right corner of the navigation bar. Then, in the dropdown menu, select preferences. Once you have done that, click the plus to add an account and add your GitHub account to your Xcode.

* **Cloning the GitHub Repository and opening the Project in Xcode:**
Open the GitHub repository you wish to clone (the link for ours can be found [here](https://github.com/luisc2000/IOSHapticApplication)) and click the green clone or download dropdown button. Then, you can click open in Xcode and the GitHub repository will open in Github. Now in the navigation bar, you can see an option for Source Control. This option allows you to push and pull code to and from the repository. Now, you have successfully set up your coding environment and are ready to develop your application.

***

### Instructions for Running Demos:
* **Testing on a Simulator:**
One easy way to run your application is through a simulator running through Xcode. In the top bar shown, you can select which device you want to run your application on. Then click the “play button” in the top left corner (also shown below) and that will build your application and open a simulator. 


* **Testing On An Actual iPhone:**
In order to test on an actual phone, connect the phone to the Mac you are running Xcode on. Then, you should see your iPhone in the dropdown menu and you can select it. Next, select the blue highlighted Haptic Performance Platform, and select your team. You may also have to select your project, in this case “Haptic Performance App” under where it says “PROJECT”, and change your iOS Deployment Settings to a lower number. You will only need to do this step if you get an error saying that the iPhone you're using is not running on an iOS version 15.5 or later but it is also an easy fix. After that, the application will open on your iPhone. Testing the app on actual iPhones is a key step in the development process as you will encounter many bugs in your application that will not show up when merely running on a simulator. There will also be different issues with each type of phone tested so it is really important that you must try your app on as many different iPhones as possible.

***

### Server/Postman Instructions:
Our mock server can be found here: https://68f21c9d-8c26-4281-b296-1e4d5504c672.mock.pstmn.io/.
This mock server was created using Postman. This URL is linked in our project under the “JSON.swift” file. If you wish to create your own mock server, you can head to postman and navigate to the “mock server” tab. There you can create a new mock server. If you decide to create a new mock server, you can add the new URL to the “link” variable in the ```IOSHapticApplication/Haptic Performance Platform/JSON.swift``` file. If you wish to change the JSON object that the mock server returns then you will also need to change the API struct that is in the “JSON.swift” file to exactly match the object that is returned by your mock server.

***

### Tests:
Our group and the stakeholder have ran multiple tests together to ensure that the application runs as expected in a physical iPhone. During this process, we fixed many bugs that were not noticeable when we ran through the application virtually. Therefore, it was really important for me and my team to test the application with an iPhone and not only through the simulator. Some–but not all–of the tests that we did were: 
* Check that the API was correctly being called.
* Check that the application was correctly using the JSON object returned by the API.
* Check that the button sizes are displayed correctly on many different iPhones.
* Ensure that the game logic was implemented correctly as expected by the stakeholder.
* Ensure that the game logic was implemented correctly as expected by the stakeholder.
* Make sure that the user cannot go back to previously completed screens.
* Make sure that the user flips all radio buttons before being able to move to the next screen.
* Textfield validation for the two textfields at the beginning of the application.
* Buttons take you to the correct pages.

***

### Bugs:
* Game1: Upon making the button sizes percentages from the fixed sizes that we initially had, the application screen seems to move up when playing the game. (Note that this only happens when the user first presses any of the 1-9 buttons)
* Game2: No bugs here!
