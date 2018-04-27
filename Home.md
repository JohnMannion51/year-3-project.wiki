# Professional Practice in IT
## Year 3 Project Fit-App
### John Mannion G00340314                                                                                                  
### Ray Mannion G00340315
### Project supervisor: Martin Kenirons

## Introduction
In this repository you will find a project that we decided to build as a 3rd year project for our module professional practice in IT. We choose to work together as the module was to be treated as a real world scenario within the IT industry. This involved a lot of collaboration between us and we had regular meetings, when necessary, with our project supervisor Martin Kenirons. We decided to create a fitness tracker app for our project. The technology we choose to use was ionic 3. This is a relatively new method to create progressive web applications [(PWA)](https://ionicframework.com/). This new design approach allows applications to be created on your PC and viewed in your web browser in the form of android, ios & windows platforms. The application will allow multiple users to connect to a database [(Firebase)](https://firebase.google.com/?gclid=EAIaIQobChMIr4PYua3T2gIV7LDtCh2JGwUxEAAYASAAEgL4ivD_BwE) and create their own account. The user must provide a username (email address) and a password (more than 6 characters). The user will then have access to their own diary where they can log details such as:
* Date
* Activity
* Duration
* Meal they had 

The application will also allow the user to track their position, using longitude and latitude coordinates, and also place a marker on a map indicating the users current location. 

## System Requirements
* To run this application you must [install](https://ionicframework.com/docs/intro/installation/) ionic
* Install the latest version of [Node.js](https://nodejs.org/en/)
* Have the latest [Angular](https://angular.io/) installed  
* A familiarity with the command line on your chosen operating system (e.g. windows, ios, linux)
* An IDE for coding the application such as [visual studio code](https://www.visualstudio.com/xamarin/?metia_source=search&metia_campaign=evergreen&metia_adgroup=a&metia_ad=1&gclid=EAIaIQobChMIweuP4LLT2gIVqbXtCh3M9gLDEAAYASAAEgJ_ovD_BwE)
* Internet access

## Technology Used
### Ionic 3
Ionic is a complete open-source SDK for hybrid mobile app development.
The original version was released in 2013 and built on top of AngularJS and Apache Cordova. 
The more recent releases, known as Ionic 3 or simply "Ionic", are built on Angular. 
Ionic provides tools and services for developing hybrid mobile apps using Web technologies 
like CSS, HTML5, and Sass. Apps can be built with these Web technologies and then distributed 
through native app stores to be installed on devices by leveraging Cordova. 
Ionic was created by Max Lynch, Ben Sperry, and Adam Bradley of Drifty Co. in 2013.

### Angular
Angular is a platform that makes it easy to build applications with the web. Angular combines declarative templates, dependency injection, end to end tooling, and integrated best practices to solve development challenges. Angular empowers developers to build applications that live on the web, mobile, or the desktop

### NodeJs
Node.js is an open source, cross-platform runtime environment for developing server-side and networking applications. Node.js applications are written in JavaScript, and can be run within the Node.js runtime on OS X, Microsoft Windows, and Linux. Node.js also provides a rich library of various JavaScript modules which simplifies the development of web applications using Node.js to a great extent.

### NPM (Node Package Manager)
NPM is a package manager for Node.js packages, or modules that hosts thousands of free packages to download and use. The NPM program is installed on your computer when you install Node.js. The packages can be reused over and over again in each application.

### Firebase Database
Firebase provides a realtime database and backend as a service. The service provides application developers an API that allows application data to be synchronized across clients and on Firebase's cloud. The company provides client libraries 
that enable integration with Android, iOS, JavaScript, Java, Objective-C, swift and Node.js applications. The database is also accessible through a REST API and bindings for several JavaScript frameworks such as AngularJS, React, Ember.js and Backbone.js. The REST API uses the Server-Sent Events protocol, which is an API for creating HTTP connections for receiving push notifications from a server. Developers using the realtime database can secure their data by using the company's server-side-enforced security rules. Cloud Firestore which is Firebase's next generation of the Realtime Database was released for beta use.

## Implementation
We started our project by updating our current version of ionic to the latest version (Ionic 3) and did the same for our current version of Nodejs. We then created a new repository on github and added our supervisor as a collaborator on the project. Once we had decided on the main goals/aims of the project we began coding the app. We created a user login page to take in user details and then we implemented each user with an individual todo list. We then linked our app to our database (firebase) using the firebase API. Once this was working we focused on creating a map page that would allow users to track their location. This was achieved using the google maps API and injection background geolocation into our app. The tracker system proved very difficult to get working correctly i.e. track user movements and log details into the database. 

## Running The Application
### To run on your computer
* you must have ionic installed on your computer
* download or clone the git [repository](https://github.com/JohnMannion51/year-3-project.git)
* cd to the project using the command line (C:/Users/UserName/Downloads/year-3-project)
* once you are in the project folder run the command ionic lab
* the application, once built, will open in the browser of your computer
### To run on your smart phone
* download and install the ionic view app (Android, IOS)
* open the app and enter the app id: 3a3d86d2

## Features
The following features are included in the application
* Allow multiple users to create accounts
* Allow the users to securely login to the application
* Allow each individual user access to their own private information
* Allow the users to create a diary of activities
* Allow the users to view previous data entries
* Allow the users to locate their position using longitude & latitude coordinates
* Allow the users to add a marker on the map to identify their current location
* Allow the users to reset their password, via email, if they forget their password
## Screenshots
### Log-in/Sign-up
![Screen 1](https://github.com/JohnMannion51/year-3-project/blob/master/src/assets/img/screenShot1.PNG)
### Data Entry & Storage
![Screen 2](https://github.com/JohnMannion51/year-3-project/blob/master/src/assets/img/screenShot2.PNG)
### Map Location & Marker
![Screen 3](https://github.com/JohnMannion51/year-3-project/blob/master/src/assets/img/screenShot3.PNG)
### Password Reset & Logout
![Screen 4](https://github.com/JohnMannion51/year-3-project/blob/master/src/assets/img/screenShot4.PNG)

## Limitations
Throughout the development of this application there were some limitations. The aim was to create an application that allowed users to login and document their day to day activities in relation to an exercise/activity they were doing and log their movements. The application does allow for the majority of these features however we were unable to include the option to document the movements of the user using the background geolocation function in ionic. This issue will be dealt with in the near future but for now it remains an unavailable option for the user. 

## Known Bugs and Issues
Having previously worked with both ionic 1 & 2 in the past we were aware of some of the shortcomings of using ionic. The developers of ionic have tried to address some of these issues but there is still a lot of room for improvement. The main issue we encountered was an error message stating "ionic core native" was missing. This caused some serious frustration given that we knew it was present within the application. This issue was resolved eventually by removing the plugin in question and removing ionic native core and then reinstalling them again. Another issue with ionic was the release of the new command line interface which resulted in new updated commands such as "ionic plugin add corodva-plugin-geolocation" which has now been updated to "ionic cordova plugin add corodva-plugin-geolocation". When using github to save work on the project we found that each time we cloned the project we had to install the dependencies for the project even though we had used commands such as " npm install @ionic-native/geolocation --save" which should have eliminated the need to install them each time.

## Recommendations for Future Development
I would encourage both new and experienced developers to give ionic a try. There are still a lot of issues that will most likely be dealt with with future releases but it is a good learning tool and the installation and setup is quite an easy process. 

## Conclusions
Building this application with ionic was a nice project to work on but it did cause some frustration. We wanted to create an app that could track and log user movements and store them in the database but we were unable to succeed 100%. Working with github and collaborating with our supervisor was a new experience for us in relation to a software development environment but it was one we both enjoyed and look forward too future collaborations.

## Useful Resources
### [Install ionic](https://ionicframework.com/docs/intro/installation/)
### [NodeJs](https://nodejs.org/en/)
### [Firebase](https://firebase.google.com/?gclid=EAIaIQobChMIr4PYua3T2gIV7LDtCh2JGwUxEAAYASAAEgL4ivD_BwE)
### [Visual Studio Code](https://www.visualstudio.com/xamarin/?metia_source=search&metia_campaign=evergreen&metia_adgroup=a&metia_ad=1&gclid=EAIaIQobChMIweuP4LLT2gIVqbXtCh3M9gLDEAAYASAAEgJ_ovD_BwE)
### [Ionic Tutorial](https://www.joshmorony.com/build-a-todo-app-from-scratch-with-ionic-2-video-tutorial/)
### [Map Tutorial](https://www.djamware.com/post/58f4da2080aca7414e78a638/step-by-step-tutorial-of-ionic-3-angular-4-and-google-maps-directions-service)
### [Firebase Tutorial](https://www.djamware.com/post/5a629d9880aca7059c142976/build-ionic-3-angular-5-and-firebase-simple-chat-app)
### [Instruction Video](https://youtu.be/KfL87K3usFQ)





