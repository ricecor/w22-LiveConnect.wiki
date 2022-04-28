Prepared by Corey Rice, Jhoseph Ruiz, and Jacob Stone
## Abstract
When planning for work events or social gatherings, it is necessary to ensure a system of communication between the event organizers, and people attending. In this project, we utilize the iOS platform to create an app capable of connecting people and organizing gatherings with ease. Users will be able to reduce the time-consuming process of coordination by using event templates, polling capabilities, messaging services, location search in map, notifications, and invitation services. In addition, we discuss future implementations for a website platform and an Android app equivalent.

## Introduction
Users initially interact with our application by either downloading from the Apple App store or by invite from a friend. The user is able to receive invitations to join events and groups by way of text, email, social media like twitter, or a simple link that a current user can share on other platforms. After downloading the app, the user can sign-in/sign-up with email and password and enter in their profile name. The user will then be pushed into the home screen of the app. This is where users will see the events that they are currently participating in with options on the screen to explore the preferences, map, invitation, event creation, and finally sign out features. The preferences feature allows the user to change basic information like their birthday and gives the template for the app to change languages based on the users preferences. The map feature allows the user to explore the map of the world using MapKit. The user is also able to search for specific locations based on the address or name of the location. The user can then drop the pin to save the location. The event creation feature allows the user to create new events and add information such as the name, event date, and users. Lastly using Message Kit, the polling feature and messaging based services are able to be deployed for use by the user. Polling will help the users decide event details like location and change of time if needed, the messaging allows the user to fully communicate with the entire group in realtime. 
<img width="783" alt="Screen Shot 2022-04-28 at 19 10 20" src="https://user-images.githubusercontent.com/70761885/165862179-db2bad3f-0255-4032-a0fb-61eaea9499a9.png">

_Figure 1: System Overview_

# Live Connect: A Social Gathering App

One of the most important and basic features of any app is the initial landing page. Where the user will open the app and see if they need to log in or sign up. The log in screen will be composed of the sers email address and password they created and using Firebase Authentication, we can verify the user to see if they are already in our database.

<img width="1107" alt="Screen Shot 2022-04-28 at 11 17 29" src="https://user-images.githubusercontent.com/70761885/165862243-7ed2a6b0-f295-40f4-a096-517d0e0a91ae.png">

_Figure 2: Firebase Auth_

The users in the screenshot show as anonymous users because this helps the database with user specific information and detecting differences between people and when they sign in. Without this feature turned on through the database, the user could sign in with the same credentials but not access the same information that they did previously. It would treat them as a guest user which is not ideal. Using this important keynote for 

### Map Search Feature
One important element of this project was the map search feature. This feature allows the user to use Apple maps with a search bar at the top that allows them to search for places within the current viewing region. Once the user types a desired location, for example “coffee”, a tableView will show all the current coffee locations nearby according to the viewing region that the user is currently seeing on the screen.
![Simulator Screen Shot - iPhone 12 - 2022-04-28 at 18 49 30](https://user-images.githubusercontent.com/70761885/165862352-64d36bbc-9b6a-45ab-b101-2d0e7760c7c0.png)

![Simulator Screen Shot - iPhone 12 - 2022-04-28 at 18 49 45](https://user-images.githubusercontent.com/70761885/165862357-4a10308b-3c05-41d7-a4cc-a1e3e842cee8.png)
_Figure 3 & 4: Map main screen and Search function_

### Polling Feature
Another important element of the project was the polling feature. This feature allows the user to create polls and send them in the respective groups. The poll itself gets saved to the local storage on the user's personal application and also saved on the firebase database.
![Simulator Screen Shot - iPhone 12 - 2022-04-28 at 13 46 21](https://user-images.githubusercontent.com/70761885/165862424-6aa2ad68-84ca-42c6-8b52-ed81a58579b4.png)

![Simulator Screen Shot - iPhone 12 - 2022-04-28 at 13 46 38](https://user-images.githubusercontent.com/70761885/165862428-370dbd11-f607-46b6-942d-05e6bd3d9f87.png)
_Figure 5 & 6: Poll creation and take poll function_

### Event Creation
The event creation feature allows the user to create a new event with a group name. The event then gets added to the user's home screen. This uses the firebase database when the event gets added, the group is saved to the collection of channels. 

### Invitation Feature
The invitation feature allows the user to invite new people to check out the app and the group. We used MessageUI to develop template messages for the app. The messages say a blurb “Come check out my group on the LiveConnect App!” with a link added to the bottom. Currently the link goes straight to the Github repository but inside firebase, dynamic links have been made to allow the user, once the app has been deployed on the app store, send the specific user to the app store or if they have the app already it will invite them to join the group. 
![Simulator Screen Shot - iPhone 12 - 2022-04-28 at 19 03 24](https://user-images.githubusercontent.com/70761885/165862521-67b3225b-3a49-4987-84da-91e2fb050f12.png)
_Figure 7: Invitation Feature_

### Messaging Feature
The messaging feature allows the user to send messages within a specific chat to other users. The chat can be peer to peer or a group message depending on how many people the chat is open to. The messaging feature uses Firebase, MessageKit, and SwiftUI to provide the users with a pleasant experience. The Firebase helps to upload data to each chat in real time. The messageKit helps for the framework of the message and sending it as a message data type. And the SwiftUI helps for styling features of the chat interface, and the messages themselves. The messaging feature gave us the most trouble this semester as it added the task of integration into every single sprint. This slowed us down in the beginning but was sped up halfway through the semester. Finally the .xib files that the messaging is based around gave us a lot of trouble implementing as no storyboard files can work with .xib since it is an older version of programming on Xcode and there were no retroactive capabilities. 
![Simulator Screen Shot - iPhone 12 - 2022-04-28 at 19 15 55](https://user-images.githubusercontent.com/70761885/165862623-8d8649db-2342-42e8-be9d-752f315cef71.png)
_Figure 8: Message Feature_

### Notification Feature
This was one of the last issues that the team worked on. We found that we could create notifications within the application itself but could not send any outside notifications due to Apple developer licensing. After talking with our sponsor, we were able to get the licensing for the app but it did unfortunately come with only a week left in the semester. This meant that the features code was added to the repository itself but was not able to be integrated into the application whatsoever. 

## Areas of Technical Growth
### Jhoseph
Through reading several Apple documentations about Firebase, Mapkit, remote and push notifications, I became more familiar working with iOS development, and Apple products.  Specifically, I had no knowledge of Push notifications, and MapKit nearby search places API.

During the winter semester, I focused my efforts on helping my group members, and learned to ask for help whenever I needed.  At the beginning, I mostly focused on researching Firebase, any APIs we needed, and debugging integration problems. 
Now that we reached the end the semester, I mostly concentrated on the Map Search feature, biweekly reports, poster design and presentation, and integrations problems that came with that

Although I did not personally work with other features, through many interactions with Jacob and Corey, I have learned a lot from their coding experiences, and the ethics of working with a Sponsor. With that said. I believe that my coding skills, and work ethics have grown significantly during the course of this semester.

### Jacob
During this semester, I was able to learn a lot more about building projects in XCode. I was able to learn new research methods for deploying views programmatically instead of storyboard files, and was able to research new topics better than before. 
During the winter, I focused on a few different features for the application. I started off with making the login and signup page templates. I then created the preferences and event creation template storyboard files. Lastly I worked on the polling feature. The polling feature took the most amount of time taking over a month and a half and leading all the way up to the final day. The one thing that I learned the most from this is nothing will go the way you want it to. No matter how many tutorials or research methods you find, they will probably not work for your program. I learned a lot about time management and the big takeaway from this is that breaking the issues up into smaller tasks helps the most. 
Overall I learned a great new deal about coding with XCode and programming on the iOS platform

### Corey
Throughout the semester, I have learned on several different occasions the importance of integration early on in the process. Especially when it comes to XCode, a platform that is not friendly for group programming. I was able to confidently pick up new skills like creating apps programmatically instead of using a storyboard file and became an expert problem solver with the addition of each new feature into .xib files. 

During the winter, I focused my attention on the messaging features of the app. I was able to construct the framework for the entire chat functionality from a free to use open source licensed tutorial that used Messagekit. This tutorial was a big help in walking through the set up of the chat, how to make different rooms, and how to link up firebase. This project grew my understanding of firebase and how to utilize this program to create a group messaging application on most mobile formats. My next role in the group project was to handle all of the integration for the application. The integration in this project was hard and tedious. The framework for messageKit works best with .xib files as they are individual cells that are added to the view. When making the rest of the application, most of us were well versed in creating code for storyboards. This means that there would have to be someone that integrated storyboard files to match up and communicate with .xib files. This problem solving helped me grow technically at an exponential level. This is because each and every error and integration was different in its own sort of way. The errors could not be fixed by simply looking up a Apple dev form or stack overflow. This was real time problem solving. Overall my technical growth has been outstanding in this capstone project with XCode, Swift, and iOS development. 

## Repository Organization and Management
To organize our repository we started with a couple of branches, main, bug, development, documentation, enhancement, and feature. These sections were to organize pushes that matched the title. The main branch holds the final copy of the application with the work that needed to be done. We later added the integration branch because we found that to be a big task that needed to be its own branch. To keep all of these repositories and pushes organized we used Zenhub to keep everyone's tasks in line. This allowed members of the team to know what they are responsible for and when it was due. This also allowed for coordinated pushes to branches.

## Software Engineering Code of Ethics and Professional Practice
### Principle 1: PUBLIC
1.01. Accept full responsibility for their own work.

_We acknowledged each member’s contribution throught GitHub’s commits, Sprint Reports, and Poster presentations._

### Principle 2: CLIENT AND EMPLOYER
2.01. Provide service in their areas of competence, being honest and forthright about any limitations of their experience and education.

_This principle was incorporated by handing tasks that fit each individual’s strength, and skills. At the beginning of each Sprint sometimes tasks were swapped when setbacks were encountered, and any incoming issues were reported to the sponsor._

### Principle 3: PRODUCT
3.02. Ensure proper and achievable goals and objectives for any project on which they work or propose.

_This principle was directly incorporated through the use of Zenhub, where we set up goals for each sprint, assigned a member(s) and points to each task, and marked then as done whenever an issue(goal) was completed._

3.13. Be careful to use only accurate data derived by ethical and lawful means, and use it only in ways properly authorized.

_This principle is demonstrated by adding the distribution and copyright permissions for use of used resources at the top of each file that contains code in Github._

### Principle 6: PROFESSION

6.09. Ensure that clients, employers, and supervisors know of the software engineer’s commitment to this Code of ethics, and the subsequent ramifications of such commitment. 

_This principle is fulfilled by handing out to our sponsor, the feasibility, and final report which contains these Software Engineering Code of Ethics and Professional Practice._

### Principle 7: COLLEAGUES
7.03. Credit fully the work of others and refrain from taking undue credit.

_This principle was demonstrated by using Sprint journals and Github to record any work on the project in a publicly accessible location. We also, added the distribution and copyright permissions for use of used resources at the top of each file that contains code in Github._

7.04. Review the work of others in an objective, candid, and properly-documented way.

_This principle was demonstrated by completing biweekly peer evaluations for each team member’s work during each Sprint. We also used Clockify, and Zenhub to track each member’s work, and the current team overal progress by using a burndown chart._

### Principle 8: SELF
8.04. Improve their understanding of the software and related documents on which they work and of the environment in which they will be used.

_Our group has experienced a vast growth in our coding skills by reading online documentations, mobile development by creating an iOS app, and critical thinking by solving problems encountered, while also preserving a professional work ethics with our sponsor._

## Teamwork Reflection
We had bi‐weekly meetings with our client and weekly meetings with our group. Because of the frequency of our meetings, we did not often struggle with teamwork. We also stayed in constant communication through discord messages between groupmates and weekly emails with our client. We organized the tasks to be fairly modular and to fit each individual’s skill set. For instance,Corey focused on Messaging and integration due to his background gained in .xib files and programmatic programming in iOS development; Jacob focused on building the polling feature and creation feature due to his familiarity with storyboards and front end app development; and Jhoseph focused on developing the map feature and exploring notification services due to his experience and work with MapKit. Thus, to have a successful capstone project, we recommend two main goals: open and constant communication throughout and efficient task management.

### Conclusion
Throughout this semester our team was able to develop a prototype iOS app that our sponsor will now have as a good starting point for the future. Utilizing Firebase technologies, we have deployed a messaging system that collects from multiple
simultaneous users. Using swift and storyboard files, we are able to programmatically create any feature for the app without the use of a main.storyboard file. We developed a dynamically locating map feature with search and pin sub features added in. A user can utilize this application as a tool to provide insights and expedite the process of group event creation as efficiently as possible. This project is best seen as a proof of concept that can help demonstrate how a tool and workflow of this nature may be helpful for event creation in the future. 

### Major Challenges Encountered
Our team faced a number of challenges early in the development due to multiple unforeseen circumstances. We were forced to work around a number of limitations of Xcode such as its lack of peer programming for applications and the somewhat complicated nature of its .xib files. The booking feature was also extremely limited as one group mate dropped the course and did not provide his work for us to build off of . We had to spend a significant amount of time researching other external documentation sources for polling, messaging and notification features. 
We also encountered a number of challenges incorporating Firebase into our project as the rules of use had expired and would not update locking us out of the database. Due to limitations of firebase, we were unable to finish the polling feature. This forced us to only provide a template for the user to poll with. The firebase issue forced us out of time and could not retrieve data from firebase with enough time to work on the template. Eventually we decided to leave the template and make sure the app had a neat appearance and good usability design. Overall our effort estimations for the various issues for each development sprint were not nearly accurate enough, however we did run into a few issues that were easier than expected. From these complications, we learned more time-management and communication skills to help the app better flow together.

### Future Work
We discovered throughout the development of this project that this application would be
best suited as iOS. In the future, work could be made to expand and create a web based application as well as an android similar application to allow more access to more users. Other future work for this application would be continuing on with the app to provide the user more features such as booking to better help the user plan events. The app could also supply more features within the polling data work to allow for different types of polling to occur as well as viewing past polls for enhanced decision making. 

### Keys to Success
Our team feels that the curriculum at GVSU did an excellent job preparing us for this capstone project. Many of the early goals of the course such as Git repository management and agile development were already familiar to use from previous courses. We feel our commitment to weekly team meetings and regular communication with our sponsor and team members allowed us to smoothly complete the project with very few issues. To reiterate our statement in our Teamwork Reflection: to have a successful capstone project, we recommend two main goals: organized planning of the project up‐front and open andconstant communication throughout.









