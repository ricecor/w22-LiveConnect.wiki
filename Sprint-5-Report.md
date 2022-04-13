Prepared by: Corey Rice, Jacob Stone, Jhoseph Ruiz

# Intended Progress
Team LiveConnect started this sprint by adapting to an even distribution of work to three members instead of 4, where notifications and Firebase issues as well as integration, polling features, and a poster were worked on. 

Corey’s goal was to create a sign up screen for users to create an account with their email that is encoded and saved in firebase. Another one of Corey’s goals was to clean up integration with the map search feature. The sign up feature was solved by doing some research into how email sign ups work for firebase and how that firebase authentication works with xcode. The integration aspect was resolved by changing how the search bars storyboard file was utilized and created. Instead of a xib file, the storyboard file allows table views that will handle the population of the search results.

The goal for Jacob was to create the app polling feature inside the messaging feature. This feature evolved into an epic and involved emailing professors for help and changing the way the polling was sent into the chat. The polling feature was completed with a hardcoded workaround but now needs to be tested if it works with the firebase database. Since the database was having issues with connectivity this sprint, the hardcoding will be changed and tested with firebase. This last issue will be pushed into the final sprint. 

Jhoseph was in charge of helping with map’s integration by learning about Xib files, coordinating with the team about the future of push notifications feature and creating a poster template. All tasks were completed except push notifications since we are currently waiting for our sponsor to obtain an Apple developer account.

# Progress Reflection
The progress this sprint for Corey was fulfilling and successful as he was able to have a good work flow with integration and creating a signup page from the ground up was fulfilling. There were some problems with firebase which caused errors but overall Corey was satisfied. Corey was also very satisfied with the work that the group has done over the past sprint. With the loss of a group member everyone kept their head up and was able to keep moving forward as a group and put the time in with Corey and others picking up work that was left behind.

Jacob was able to finish the tasks that he set out to accomplish during this sprint. He had some troubles with the firebase connectivity but was able to accomplish the most he could given the circumstances. The progress was right on par for a normal sprint period. Overall the sprint had given Jacob some hopes about finishing everything on time instead of having new issues to add to the next sprint. 

Jhoseph is more than satisfied with the group’s progress. However, he was having a hard time working with Xib files. Corey was showing Jhoseph a crash course on how to use them, but still he needs more practice. The rest of tasks assigned to him were accomplished, and reviewed by the group successfully.

# Problems Encountered
A lot of Corey’s problems stemmed from firebase for this sprint. The rules in our firebase data base had expired which caused some functionality inside the application to, obviously, stop working. This problem was addressed several times over the course of the sprint with Corey creating new databases with new rules, or changing the existing rules to ones that were found through research. This problem was later resolved with the help of Jacob finding an article that stated that the date in the original rules can be extended. Corey went in there and installed this temporary and the database is working. Corey is also bad at remembering to update and turn on clockify which was a problem for this sprint that Corey plans on fixing for the next sprint.

One of the main issues that Jacob had was figuring out how to send the poll into the chat as a message. This issue started as trying to figure out how to change Corey’s code for MessageKit and evolved into learning about what firebase links could do to send the user to another part of the application. He researched different methods for sending media into a chat and came to the conclusion that it would be much simpler to send it as if it were taking the user outside of the app first and going back into the app using a firebase link. The other problem that Jacob and the team as a whole encountered was firebase issues. We found that we would have to update the rules of accessibility. We found a quick fix that will work for when we pass our work off to our sponsor. Jacob also needs to remember to update his Clockify hours more thoroughly. 

Jhoseph was tasked to help Corey by integrating the map feature along with its search bar using Xib files instead of storyboard. He had a hard time grasping the concept since this was not taught during Mobile development class. However, Corey seems to have mastered it, and is helping and showing Jhoseph ways to solve the integration problem. Also, Jhoseph was hoping that our Sponsor would have obtained the Apple Developer account, so he could work on finishing the push notifications feature. Lastly, we were all disappointed to know that we needed to change our poster background to a white one. 

# Projected Progress
Corey expects the next sprint to iron out any issues that may have come up from this sprint and work on a lot of documentation. At the end of the semester the project is going to be passed off to the sponsor so getting ahead of documentation and pass off documents will be a priority so that process is easy for both the group and the sponsor.

Jacob expects the next sprint to be a rush of documentation and final loose ends. This final sprint will be a nice end to the semester that will help encompass his work on the team a little better. He expects to finish the last small issue with firebase and polling within the week. Documentation and testing will be the last thing to work on as a group. Finally the group will be able to finish the final report and satisfactorily turn in the project to close out the semester.  

Jhoseph expects our sponsor to have obtained an Apple Developer account to finish working on push notifications. He also expects to have finished any last minute integration and polishing work by the end of the coming sprint. Lastly, he hopes the team has enough time to work on the documentation of this project.

# Update of Burndown Chart
As shown below, the team was close to finishing all its goals for the current sprint.
<img width="907" alt="Screen Shot 2022-04-13 at 16 02 55" src="https://user-images.githubusercontent.com/70761885/163260934-7ac20d9f-1bb1-40e9-afd9-c23f38be1949.png">

**Issues Created for Sprint 6**
* Finish Push Notifications Feature
   * Waiting on Sponsor’s Apple Developer account
* Pass Location Info from Map’s feature to Event Creation
   * Moved to next Sprint due to integration problems
* Receive Notification from Chat Feature
   * Moved to next Sprint due to Apple Developer Account problems
* Test Polling with Firebase database
   * Moved to next Sprint because of firebase problems
* Documentation
   * Moved to next Sprint
* Connecting or merging everyone`s work
   * Constant issue always needed for each sprint

**Sprint 6 (Final Report)**
* Fix any remaining bugs
* Create an Initial Title and Abstract
* Develop a Final Title and Abstract
* Create Lightning Talk Slides
* Present at PCEC Project Day
* Create a Final Report
* Create a Demo Video
* Obtain Client’s Acceptance Agreement

# Teamwork Reflections
Corey was very satisfied with the work of the group. The work that has been done over the past sprint was good all around with good communication. The meetings that we had were all constructive and successful.  With the loss of a group member everyone kept their head up and was able to keep moving forward as a group and put the time in. With that Corey and others picking up work that was left behind. We adjusted the schedule and made it so our work was structured around what can get done and be good additions to the application.

Jacob was happy with the team to accomplish the main goals of the group. After dropping one of our group members, the progress has been accomplished on time and within our sprint timeframes. Overall the team has progressed a lot faster with one less person and the app, although missing the features that the dropped group member worked on, will still be able to be presented to our sponsor.  Jacob is glad the sponsor was understanding of the team's issue and was able to help out in any way that he could. 

Jhoseph feels proud to see a 100% complete burndown chart. He feels that the team has been on top of everything and fixing all previous issues encountered so far. Of course, we still pushed some minor issues to the next Sprint, but he is confident of their completion by the end of the next Sprint. 

# Conclusion
To conclude, the team was able to finish the polling feature, integrating 85% of the features into one application, a firebase connectivity issue, and the poster in this sprint. The team is proud of the work accomplished this sprint and is confident in their ability to finish the project.
 


