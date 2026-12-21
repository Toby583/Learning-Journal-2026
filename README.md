# My Learning Journal

# 02 11 2026

Today I brainstormed what components and prototype I wanted to make.
My current idea is to make a prototype around trying to escape a radioactive facility, trying to avoid areas that contain radiation, and making sure your health is high enough to survive high radiation areas. This would need components of:

- Moving platforms
- Health and damage system
- Interaction system
- Dialogue system

This would be extremely exciting and fun to do.

# 15 11 2026 - COMPONENT 1 - HEALTH & DAMAGE SYSTEM

Making my first component, a health system.
Firstly, I wanted to calculate the distance between two objects, the enemy and the player camera.
For this it was neccessary to understand the distance formula.

<img width="287" height="67" alt="image" src="https://github.com/user-attachments/assets/0ffdef84-319a-4862-aa5f-6783c006f0c7" />

This is the first hurdle I've encountered, I'm trying to log every frame the X position of the character object, and its failed. The two possible fixes I have is searching within the Unity Documentation to attempt
to find the fix, or follow a tutorial for how to find position. After looking through unity discussions and so on, I realised I was using int instead of float, so replacing this fixed the issue!

<img width="715" height="626" alt="image" src="https://github.com/user-attachments/assets/644e9981-e141-46c5-8fb1-13c6a4ddce30" />
<img width="1316" height="797" alt="image" src="https://github.com/user-attachments/assets/cb54f10f-179a-477a-be8a-525b54027103" />

I successfully managed to use the distance formula to calculate the distance between the character and the enemy!!!
<img width="630" height="861" alt="image" src="https://github.com/user-attachments/assets/3f65ae29-6a10-47dd-9146-c7a4a8fbe2aa" />

The next step is to find when the enemy is close to the player, then cause damage. I will make both the damage and distance a public float so it can easily be changed.
To calculate damage, I will put an if statement in the update method to check the players distance to the enemy, and subtract a damage value each frame.
With checking if distance <= distance to check for, set take damage to true and subtract damage from health.

<img width="465" height="353" alt="image" src="https://github.com/user-attachments/assets/39985090-6470-4b1d-9999-ba67aaf708db" />

FOR TIME JOURNAL: 15/11/2026 / 3 hours / 2pm - 3pm, 9pm - 10pm / Created code to check distance between two objects using the distance formula, created a damage system that works if the distance is within a certain
amount.

# 16/11/2026

Today I am continuing component 1 by adding a health kit system, where I want to use collision detection to see if the player object comes into contact with an object tag "health_kit". I have faced a problem of
my code not working.

<img width="552" height="165" alt="image" src="https://github.com/user-attachments/assets/856982e3-76b3-4ae1-9d28-8086c371e601" />

I discovered that the issue was using OnCollisionEnter instead of OnTriggerEnter, since I was using On Trigger for the object, and also not using Compare Tag. It now works as it should.
What I've done so far is essentially the health and damage system, but I will tomorrow add some more features!

FOR TIME JOURNAL: 16/11/2026 / 1.5 hours / 7pm - 8:30pm / Continued working on damage and health system, adding code using on trigger enter to provide more health to the player when close to a health kit object.

# 16/11/2026

Today I completed the code for my component one, the scene contains a moveable character, using a very simple input actions tutorial: https://www.youtube.com/watch?v=q-VfsQQlji0 , an enemy that damages you if you get close, and some one time use medkits that will heal you! The next component I will be making is an interaction system.

<img width="977" height="698" alt="image" src="https://github.com/user-attachments/assets/f1422e0c-6afa-4d56-b79a-d21065af78f1" />


FOR TIME JOURNAL: 18/11/2026 / 1 hour / 4pm - 5pm / Finished component one, adding a very simple character movement and ui.

# 19 11 2026 - COMPONENT 2 - Interaction system

Now it is time to move onto my next component, an interaction system. To do this, my idea is to use an on trigger event and show a ui element combined with a bool set to true, allowing the player to interact
with the object. Before doing this, I created my GitHub repository. The first issue i have faced is the input not being registered:

<img width="598" height="351" alt="image" src="https://github.com/user-attachments/assets/ceb5585a-188a-41cc-9b47-cb151ef28ed2" />

FOR TIME JOURNAL: 19/11/2026 / 1 hour / Started working on component 1, an interaction system, hit a wall where the code didn't work.

# 20 11 2026 - COMPONENT 2 - Interaction system

The issue I faced yesterday with the interaction code I made is the input not being registered. I found the issue was OnTriggerEnter only gets called once, then after its called I should be able to 
press E to log a message, with it failing. My solution is to have an update where if ready to interact = true and input is true, then log the message. For the OnTriggerEnter event, I added an OnTriggerExit event aswell
with them containing ready to interact = true on enter, and ready to interact = false on exit.

This worked as I hoped it would:

<img width="637" height="575" alt="image" src="https://github.com/user-attachments/assets/4f849e90-7915-4d88-b1c8-1a0abb49197f" />

<img width="364" height="182" alt="image" src="https://github.com/user-attachments/assets/d7a9b976-37dc-4839-8bd3-c88d044ce426" />

The next thing I want to do is show a UI element when you're able to interact with the object for an example of how you could use this component. After making text appear when the player hits the collider of the interactable object, I created an example of an interaction
event, where using transform.translate, created code where the object moves up. An issue that came up was the object only moved up a little then stopped, after having another look I realized it was because the code
was placed inside of the if statement requiring two fields to be true, press E and have ready to interact be true. To fix this, I added a bool named is Moving, and made another if statement to check if this bool is true, then make the interactable object move up.

<img width="524" height="737" alt="image" src="https://github.com/user-attachments/assets/0f68dc0b-2d33-4bfa-a7b3-a4eb3b63bfaa" />

This is essentially the whole of the component, now I need to make sure it works correctly and write up the documentation for it.

FOR TIME JOURNAL: 20/11/2026 / 1 hour / Finished the code for component 2, working on documentation.

# 24 11 2026 - COMPONENT 2 - Interaction system

Today I wrote up the documentation for the interaction system, and made sure there were no bugs within the code. The next component I will be working on is moving platforms.

FOR TIME JOURNAL: 24/11/2026 / 1 hour / Wrote up documentation for Component 2 - Interaction

# 26 11 2026 - COMPONENT 3 - Moving Platforms

Today I am working on my next component of moving platforms, where my initial step was to create my repository on GitHub. 
To make the moving platforms, my memory of how it works is to place two points and make the platform move between those 2 positions.
I will be using transform.translate to code the movement.

The first problem I am facing is within my code it translates the platform forwards multiplied by speed, and when the platform collides with a point, I negative the speed to reverse the platform.
However, it isn't moving in the other direction, nor is it logging anything..

<img width="818" height="645" alt="image" src="https://github.com/user-attachments/assets/e1c45806-9219-458f-9092-9cdc8da49e1b" />

Quickly, I remembered the fix was to add a rigid body to the platform, making it work perfectly!
I will continue working on this tommorow

FOR TIME JOURNAL: 26/11/2026 / 1 hour / Started component 3 - Moving platforms

# 27 11 2026 - COMPONENT 3 - Moving Platforms

Today I continued working on the moving platforms component, where my next step is to make the player parented to the platform when standing on top of it. This is due to how the player wouldn't stay on the platform
and would fall off, so a fix is to make its parent the platform. Because the platform has a rigidbody and doesnt use gravity, but the player object does, it makes the platform tip from the players weight. To fix this,
I froze each axis on the platforms rigid body position and rotation constraints.

The code works perfectly and is controlled via a speed variable, the next step will be to write the documentation.

<img width="1146" height="696" alt="image" src="https://github.com/user-attachments/assets/8603ee0a-6f41-452f-aa10-076893579908" />

FOR TIME JOURNAL: 27/11/2026 - 1 hour / Finished component 3 - Moving Platforms

# 29 11 2026 - COMPONENT 3 - Moving Platforms

Today I finished up component 3 by writing the documentation. My next component will be a dialogue system.

<img width="1814" height="755" alt="image" src="https://github.com/user-attachments/assets/d05df593-4e37-4842-a86b-5c99f19e7403" />

FOR TIME JOURNAL: 29/11/2026 - 1 hour / Wrote the documentation for Component 3

# 03 12 2026 - COMPONENT 4 - Dialogue system

Today I started work on my final component by creating a github repositry and my unity project, where I'm making a dialogue system for 3D.

I am not confident on starting this so I'm using a tutorial to get me going: https://www.youtube.com/watch?v=8oTYabhj248

From this tutorial, I am using its section for typing the lines instead of instantly showing them.

<img width="822" height="713" alt="image" src="https://github.com/user-attachments/assets/91a8404d-d490-4075-96a0-ec84148f16b3" />

Building on top of this, I managed to make it so when you press E the dialogue UI comes up, where after the text is written, you get the option to respond with R. 

<img width="602" height="833" alt="image" src="https://github.com/user-attachments/assets/86485a02-cdae-49c1-bfcd-b7c1a9701e26" />

My next objective is to make it simpler to both use and customize.

<img width="1154" height="657" alt="image" src="https://github.com/user-attachments/assets/018eaae0-8585-4ca3-b387-68ad5ec33210" />

The dialogue works! For the component, you will initially have to press E to activate the dialogue, where it types out a sentence, and your response is yes or no. Now, I will start writing the documentation.

<img width="1081" height="335" alt="image" src="https://github.com/user-attachments/assets/e4df3192-4759-467f-999d-73acd11c81eb" />

FOR TIME JOURNAL: 3/12/2026 - 2 hours / Worked on Component 4

# 11 12 2026

Today I continued to work on the documentation for the component 

<img width="1894" height="925" alt="image" src="https://github.com/user-attachments/assets/7fe1f7b3-bb67-410e-9f72-dbc2b64b2e00" />
FOR TIME JOURNAL: 11/12/2026 - 1 hour / Worked on documentation for component 4 

# 14 12 2026

Started to create the prototype, implementing all of the components into one scene. 
FOR TIME JOURNAL: 14/12/2026 - 1 hour / Started to work on implementing the components into one screen

# 17 12 2026

Today was the submission day and I was unable to finish my work in time, so I'm using the extra week we have to finish it. Today I implemented every component into a scene, the next step will be to make a playable
prototype out of them collectively.
FOR TIME JOURNAL: 17/12/2026 - 30 mins / Implemented components into prototype

# 20 12 2026

Today I worked on thew prototype, where I've made a course you have to pass to win, I have almost completed it.

<img width="1127" height="617" alt="image" src="https://github.com/user-attachments/assets/16b48278-5cfa-422c-9e8f-693259a1428c" />
FOR TIME JOURNAL: 20/12/2026 - 1 hour / Worked on prototype

# 21 12 2026

Today I finished the prototype, it conveying all 4 components of: interaction, health & damage, moving platforms, and dialogue. In addition, I changed the health and damage system to use ontriggerenter instead of checking the distance, since its much easier. I have kept the distance calculations for the interaction system.


















