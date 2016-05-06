##Sprint Planning / Goals

Total Number of User Stories: 10

Total Number of Hours: 19

US 2: Internationalization - 2 Hours
* Assigned to: Pedro
* Allow for language settings that suit either a Portuguese or English Android user

US 9: Background and Graphics - 1 Hour
* Assigned to: Pedro
* Search for graphics to display on each screen throughout the game

US 16: Performance - 2 Hours
* Assigned to: Marcus
* Review and condense scripts to lessen the game's constraints and make it easier to organize the game

US 25: Point Scoring - 2 Hours
* Assigned to: Pedro
* Allow scoring to be done in after every game session
* Record the highest score and update it if it is beaten

US 27: Create a Health Status Bar - 2 Hours
* Assigned to: Pedro
* Create a health bar to indicate the end of the game

US 34: Boosts to Change How You Kill the Mosquitoes - 2 Hours
* Assigned to: Russell
* Create a boost that appears randomly that destroys all current mosquitoes on the screen.

US 35: Boosts to Change How the Mosquitoes Behave on Screen - 2 Hours
* Assigned to: Marcus
* Create a boost that stops mosquitoes so you can damage them freely

US 37: Add Sound Effects - 2 Hours 
* Assigned to: Nida
* Add sounds effects while the user is playing the game
* Each time a mosquito is killed, a sound effect should be played

US 38: Mute Sounds Effects - 2 Hours
* Assigned to: Nida
* Create a functionality that will allow users to mute the sound effects that are triggered each time they tap a mosquito

US 39: Spawning - 2 Hours
* Assigned to: Russell
* Expand beyond the basic spawning currently created and make a spawn plane rather than a spawn point.

##Scrums

###5/2 Scrum

Russell

1. Since we didn't officially hold scrum in class, but we did have a scrum based group meeting after class had ended, I wasn't sure if we had to put this on the wiki or not, hence why it's a day late. Anyway, from the last scrum I was able to finish up my bug spray boost and get it completed.

2. There is no next scrum as the next class session is the final demo, but the plan until the final demo is to make sure we add the Zika based game over ads and finish up the presentation for said demo.

3. The biggest impediment this time around was actually recreating the way my bug spray boost worked for the game. Originally I had based it off of game objects such as the mosquito, but the other boost Marcus has made was in the UI layer, so I had to readjust most of my original plan towards for a maintained standard for the boosts.

Nida

1. Since the last scrum, I was able to add to the design of our app with the Zika Virus Branding. During the second demo, many people agreed that our app lacked the Brazilian theme, so each team member added what we refer to as advertisements for the Zika Virus, which will appear after the user has lost the game. 

2. The next class involves the demo, so during the time before then, we will be polishing our app and making sure it is suitable for the presentation. 

3. The biggest impediment for this scrum was determining how to incorporate the Brazilian theme in our app without cluttering each screen with information and images, which might overwhelm the user while they play the game. 

Pedro

1. Since last scrum basically fixed a lot of bugs (health bar, sound system, and internationalization system), implemented the score and highs score system, add animation in the time boost, and implemented sound on and off.

2. I still hope I will be able to finish the internationalization by the end of the sprint

3. Again, this time I didn’t had any impediment during the development, most of my working time was spend on fixing bugs.

###4/27 Scrum

Russell

1. From the last scrum I've been able to create a one time boost that is called Bug Spray for a game session that destroys all of the current mosquitoes on the screen. Once used, the button is removed for the game session.

2. For the next scrum I want to polish and commit my additional boost. From there, as we have some bigger issues that requires some more time, I plan on helping my other teammates for doing them.

3. This scrum's biggest impediment was considering how to implement the boost, as it was similar to the other boost already created by Marcus. Also, I haven't been feeling the best physically this time around, so that's reduced the time I had to use for the project from the last scrum.

Nida

1. Since the last scrum, I have implemented the background music while the user is navigating through the screens of the app. I have also implemented the sound effects for the game, so that after every few mosquitos are tapped, the sound effect is played. 

2. For the next scrum, I plan on adjusting the graphics of the game in order to emphasize the Brazilian theme. During today’s scrum. we were told that our game app lacks the Brazilian theme. In order to rectify this issue, I will adjust the graphics. I will also implement the functionality of muting the background music. 

3. The main impediment for this Scrum is capturing the Brazilian theme without making the interface look cluttered. Another impediment is the muting functionality that is triggered by a slider component. I am not sure how to implement this since the slider component requires a separate method to be made to perform an acton. 

Pedro

1. Since last scrum basically fixed some bugs and helped Marcus with the boost

2. I still hope I will be able to finish the internationalization by next scrum

3. The only impediment was that I didn’t had much time to finish what I had planned to do


###4/25 Scrum

Russell

1. After our last scrum and demo, I've been able to further randomize the spawning of the mosquitoes onto a plane rather than a point. Now there is more randomized spawning which adds more challenge to the game.

2. My plans for the next scrum consist of committing the latest changes of the added spawning planes, and beginning to work on a randomly appearing boost which destroys all the mosquitoes currently on the screen.

3. This scrum's biggest impediment consisted mainly of time constraints, as I didn't have much free time so instead of getting both of my tasks done early like I had originally planned, I only finished one.

Nida

1. Since the last scrum, I have learned different methods of implementing sound effects in the game. The decision to incorporate a sound whenever a mosquito is tapped or whenever a certain amount of mosquitoes are tapped remain. 

2. For the next scrum, I plan on beginning the implementation process for sound effects, During today’s scrum, our team discussed the possibility of adding background music for the game while the user navigates between scenes. 

3. The main impediment for this Scrum is editing the scenes of other members of the team, I have to first understand how the scene that was created to include touch input works in order to add the sound effect feature. 


Pedro

1. Since last demo I manage to do the health bar, start the internationalization and change some of the game design

2. I hope I will be able to finish the internationalization by next scrum

3. This time I didn’t had any impediment in the development


##Demo & Retrospectives 
 * Total Number of User Stories Planned: 10
 * Total Number of User Stories Implemented: 10
   
 * Total Time: 19 Hours
 * Total Time Taken: 28 Hours

 * [Sprint 3 Demo Video](https://www.youtube.com/watch?v=P-bN42b7N_0&feature=youtu.be)

Code: 
 * [Project Repository](https://github.com/paceuniversity/CS3892016team1)
 * [Sprint 3 Demo .apk](http://bit.ly/zikaDefender)

Summary: When compared to our last sprint, we've improved communications further and managed to get more done this time around. The number of user stories we had planned for were actually all fulfilled, and all of the major tasks were finished earlier when compared to other sprints. We still had some issues when it came to consulting others about changes or potential changes, and overall, our app is much more polished than it was previously. It would have been great to have reached this flow in the last sprint, but reaching this point shows how much we've managed to pull off as a team.

Burndown Chart for the Sprint:

![Sprint 3 Burndown Chart](https://github.com/rgee258/CS389-Photos/blob/master/Sprint3Burndown.PNG)

Possible Things to Add if We Continue in the Future:

1. Add more gameplay depth
2. Better gameplay Features
3. Improved user interface
4. Enhanced Zika virus branding to improve our theme