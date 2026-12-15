# User Guide
By Zara Ahmed

## Index
1. [**Getting Started**](#1-getting-started)
2. [**Feature Walkthrough**](#2-feature-walkthrough)
   - [**Lobby Features**](#lobby-features)
      - [Pre-Entry (User Interfaces)](#pre-entry-user-interfaces)
        - Name Prompt
        - Sensor Status
        - Create Lobby
        - Join Lobby (Private & Public)
      - [Post-Entry (User Roles & Permissions)](#post-entry-user-roles--permissions)
        - Host
        - Participant
    - [**Physio Park Gameplay Features**](#physio-park-gameplay-features)
      - [Controls](#controls)
         - Keyboard
         - Sensor Setup
      - [Level Walkthroughs](#level-walkthroughs)
         - Level 1
         - Level 2
         - Level 3
         - Level 4
         - Level 5
3.  [**FAQ & Simple Troubleshooting**](#3-faq--simple-troubleshooting)

  
## 1. Getting Started
This user guide walks through the features a user will interact with after deploying PhysioGaming. This includes the lobby features present in the website, the gameplay features of Physio Park, and how to use the Ganglion EMG sensor as part of the gameplay. The primary users will be teachers who are hosting the game for their students for educational use and personal users who play the game for recreation. It is necessary to have a laptop with a connection to the internet. A Ganglion sensor is not strictly necessary, but it is compatible for the gameplay via Bluetooth. Our current deployed link is as follows: [CS495PhysioGaming](https://cs495-multiuserphysiogaming-iteration1-231223644907.us-central1.run.app/).


## 2. Feature Walkthrough
This section is split into two primary subsections. The first will discuss the user interface, the lobbies, and user roles & permissions. The second will discuss the gameplay itself.


### Lobby Features

#### Pre-Entry (User Interfaces):
This sections walks through every step of the process from when you first go to the deployed website. First, the user will be greeted by a prompt requesting a name. Use any name that is no more than 20 characters. If no name is manually typed, then a default name will be assigned depending on the number of players in the lobby and the order in which you joined. In game, a color is assigned to the player's character as well. The name prompt is visible below:

<img width="467" height="413" alt="image" src="https://github.com/user-attachments/assets/b5d786ff-e5ef-40ce-af98-21acd26de102" />

Next, you will see four main areas of content. The topmost area is the Sensor Status. This is where you can connect your Ganglion sensor. 

<img width="278" height="287" alt="image" src="https://github.com/user-attachments/assets/10d342e6-d103-4ae9-b299-71fddd639ae5" />

The details for how to arrange the electrode patches are listed later in this guide, but this section details how to connect the sensor itself. First, ensure that your sensor is on. Then, hit the blue "Connect" button. This should prompt a Bluetooth-pairing popup in your browser. Select the sensor and hit "Pair".

<img width="635" height="386" alt="image" src="https://github.com/user-attachments/assets/27e1dc9d-d387-4ec0-8be9-8f101ed89c8d" />

Once the sensor is properly paired, you can hit the small arrow next to the button saying "Disconnect" to see a graph and numerical value of the sensor readings. This is visible at any time, even when the sensor is disconnected. However, if the sensor is not connected, it is not reading anything. Thus, the graph will stay at a flat zero. Also, you can adjust the sensor's sensitivity using the slider. A senstivity of 100 (maximum) will always have the character jumping.

<img width="320" height="130" alt="image" src="https://github.com/user-attachments/assets/dcc8ac73-7b2b-455f-87d3-b0284e7a0c7a" />

The next section(s) involve creating a lobby. A lobby name is required for its creation. Then, select the preferred game. Pong has a max player count of two while Physio Park has a max player count of 8. Then, select the visibility of the lobby. If "Public" is selected, the lobby will populate in the leftmost container for any player to join an open session without a code. If "Private" is selected, players will need a specific join code to participate in the lobby. 

<img width="329" height="331" alt="image" src="https://github.com/user-attachments/assets/5710f6f5-d5ff-4eab-b722-655211e29818" />

To join a private lobby, obtain the code that is shared by the host and enter it in the bottommost container. Public lobbies also generate a join code, so if it is easier to type in the host's code, then simply do so. 

<img width="342" height="89" alt="image" src="https://github.com/user-attachments/assets/f9a7740d-ad0c-43a4-93dd-0512a6f1a54c" />

#### Post-Entry (User Roles & Permissions)

After the creation of a lobby, there are two primary roles. The first is that of the host. If you create the lobby, you are the host. The Sensor Status container stays at the top. Then, the lobby's name, code, and player count, game type, and visibility are displayed. On the right, it has the "Waiting" designation and a confirmation that you are the host. The players are listed to the right as well. As the host, you have the power to kick any player from the lobby as you choose. Finally, you have the option to leave the lobby or start the game when you (or everyone) is ready.

<img width="331" height="293" alt="image" src="https://github.com/user-attachments/assets/e2d062ec-33fe-4913-916f-6442118c41dd" />

The second primary role is that of the participant. The Sensor Status container stays at the top. Then, the lobby's name, code, and player count, game type, and visibility are displayed. On the right, it has the "Waiting" designation and a notice stating that the lobby is waiting for the host to start the game. All players within the lobby are visible to all participants. There is also the option to leave the lobby

<img width="341" height="287" alt="image" src="https://github.com/user-attachments/assets/d0d0a5e9-2328-4a1b-a8d7-44728a819f60" />

### Physio Park Gameplay Features

#### Controls

There are two types of controls for the gameplay: Keyboard and the Ganglion sensor. Keyboard is necessary for all of the gameplay, while the sensor is not necessary for any of the gameplay.

Keyboard: 
- Move left: A _and/or_ ← (left arrow key)
- Move right: D _and/or_ → (right arrow key)
- Jump: W _and/or_ ↑ (up arrow key)
- Death Leaderboard: Tab (Visible below)
 
  <img width="320" height="196" alt="image" src="https://github.com/user-attachments/assets/73b65cd8-175f-4353-bd7f-86d4de26f083" />


Sensor Setup:
- Jump: Clench your wrist/Tense the forearm muscles.
  - Ensure the electrode paths are place appropriately on the arm to capture the correct readings. An example of the placement can be seen in the image below. The color of the circles correspond to the wire placements along the arm. The red wire should go near the inner wrist. The brown placement should be near the inner elbow. The black (ground) placement should be on the outer elbow.

      <img width="223" height="167" alt="image" src="https://github.com/user-attachments/assets/910c2ed3-d6d0-404f-9339-dcdc6f6890f4" />

#### Level Walkthroughs

Synopsis:
The alien characters (players) are fleeing a facility out back into the wild. Their goal is to return to their spaceship by journeying through the five levels. They will traverse through the facility's leftover conveyers, switches, crates, and lava traps throughout nature to go home with the power of teamwork. 

Note: Goalflags are omitted from path screenshots for each level displayed here. This is a summary of each level. For a full playthrough of the game, view a final demo video here: [Final Demo Video](https://bama365-my.sharepoint.com/:v:/g/personal/zaahmed_crimson_ua_edu/IQChKP4gpxByRbGoqHylZm5bASne-Pb1y_t_Vkm2GvJ2VqU?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=R0RxaO)

##### Level 1:

The first level is getting used to the platforming mechanics as the aliens escape a broken facility. Simply jump across the platforms to the right until you see the goal flag. The conveyer belt halfway through will always be pushing the player towards either the right or left. In this level, it is set to the push the player right constantly, so timing the jump is important. The goal flag and lightly shaded green area indicates the level's end once **all** players are within it. Teamwork is a crucial aspect of the game, so no player can be left behind.

How Level 1 looks from the spawn point:

<img width="317" height="178" alt="image" src="https://github.com/user-attachments/assets/f0193f4b-7d86-4847-9a54-b5c330005003" />

This is the entire Level 1 path all players need to take:

<img width="479" height="188" alt="image" src="https://github.com/user-attachments/assets/3f768cf6-7a60-4485-bf53-80ee9a520b90" />

---

##### Level 2:

The second level involves more right-pushing conveyer belts over lava. The platforming requires careful timing. Once making it over the lava, one player has to jump atop another players head to jump onto the stone platform. From there, the player can hit the button and toggle the rightmost stone platform to slide out. This causes the crate to drop, creating another entry point to the goal flag that everyone can use.

How Level 2 looks from the spawn point:

<img width="319" height="179" alt="image" src="https://github.com/user-attachments/assets/b3b0c49a-25c3-4ce9-9e9f-14a93618f77a" />

The Level 2 Path that the players need to take is seen below. The blue and green represent different players. The red represents entity actions (such as the box/crate dropping down due to the press of a button):

<img width="533" height="274" alt="image" src="https://github.com/user-attachments/assets/4d078ad3-5265-4a40-9332-e038178af48f" />

---

##### Level 3:

This level introduces the player-specific switches. The switches are color coded to a player, and only that player can interact with the switch. In this level, the switches toggle moving platforms. The first switch toggles a stone block to first jump onto in the lava pit. The second switch for player two toggles the next stone block. On the middle grass area, there is another Player 1 switch. Before Player 1 presses this switch, ensure Player 2 is on the visible stone block floating above the lava to the right. Then, toggle the switch. Player 2 will progress to the right side of the level in which there is a switch for them. This will send a stone block to pick up Player 1. Toggling Player 2's switch again will bring Player 1 back (as long as they ride the stone platform safely). Any other players should hitch a ride with Player 1 or Player 2 via multiple trips or stacking. Then, the goal is a simple jump away.

How Level 3 looks from the spawn point:

<img width="315" height="179" alt="image" src="https://github.com/user-attachments/assets/7849fca9-32f2-4891-b4cb-5cf5447d444d" />

The Level 3 Path that the players need to take is seen below. The blue and green represent different players. The red represents entity actions (such as the player-specific switches toggling the movement of the stone platforms):

<img width="691" height="225" alt="image" src="https://github.com/user-attachments/assets/427ad87e-620b-42a9-952b-3cc035d5e44e" />

---

##### Level 4:

This level involves all previous mechanics at a higher difficulty. Player 1 must stay outside the hill for the most part. First, Player 1 must stack atop another player's head to hit the first switch. Then, the use the platforms to get up on the tree's leaves. Meanwhile, the switch Player 1 just hit triggered a moving platform. Player two gets up on this platform and rides it to the conveyer belts hidden inside the hill. Upon Player 2 reaching the second conveyer belt, Player 1 must hit the second switch atop the trees. This triggers a vertically moving platform with Player 2's vicinity. Player 1 can time hitting the switch again to pause the platform's movement. Player 2 hops on, and Player 1 subsequently toggles the switch again. Player 1 is presumably standing on the stone block in the trees at this point. Player 2 hops off to the second level of the hill and hits the blue switch. This toggles the stone block to move horizontally towards the hill (and back and forth). Player 1 can hop off the stone block when it gets close to the hill and go to the top. Meanwhile, Player 2 hits their red button. This slides a stone block out of the way so they can safely exist from within the mountain. Then, some simple parkour allows them to reach the summit alongside Player 1. All other players can follow behind/with either Player 1 or Player 2.

How Level 4 looks from the spawn point:

<img width="317" height="178" alt="image" src="https://github.com/user-attachments/assets/6e0b35c6-d7dd-4172-a018-aabd2b7df331" />

The Level 3 Path that the players need to take is seen below. The blue and green represent different players. The red represents entity actions (such as the player-specific switches toggling the movement of the stone platforms):

<img width="436" height="289" alt="image" src="https://github.com/user-attachments/assets/641b05c3-0377-42d7-bd30-d8f48cb9c388" />

---

##### Level 5:

The final level is a culmination of all the aliens' efforts in getting home at the peak of sunset. All players must push aside the crates to enter the secret hidden mountain. Then, all players must use the platforms to make their way up. Soon, there will be a branching off point. Player 2 goes towards the right where there are stacks of crates. Their job is to push the crates so they are able to get to the higher left platform where their switch is. Sliding a few of the top layer crates to the left (by being on their right sides) makes this possible. Meanwhile, Player 1 goes to the left through some jumps and comes across a wall blocking their color-coded switch. The switch Player 2 just hit moves this wall, allowing them access. Finally, both players must prepare for a high-tech floating elevator to appear from beneath them. Some properly timed jumps allow for all players to get onto the elevator and ride it up through the mountains and into the sky where the spaceship awaits. All players must jump off the platform before it descends down again. Once the players are in the spaceship area, all of them jump at the same time to trigger the level and game completion together!

It should be noted that it is possible to miss the elevator platform. If this happens, don't fret. It is on a cycle that will continue going back down and up again as long as the game is running. Thus, another player can always catch a ride and join their friends up above.

How Level 5 looks from the spawn point:

<img width="317" height="180" alt="image" src="https://github.com/user-attachments/assets/87d28ba6-4192-4020-8b4a-ceabb416e74d" />

The Level 3 Path that the players need to take is seen below. The blue and green represent different players. The red represents entity actions (such as the player-specific switches toggling the movement of the stone platforms or boxes themselves):

<img width="424" height="612" alt="image" src="https://github.com/user-attachments/assets/ce55db7a-1748-4984-bfd5-8c43b8704f5e" />


## 3. FAQ & Simple Troubleshooting

- Failures: Dying to lava on the ground is a common failure. This simply resets the player character back to the starting point.
- Trailing players/Slightly offset collision: This is most noticeable in the final upwards elevator. Don't fret as this is a mild issue that shouldn't effect much else. Same reasoning applies to slightly trailing characters and if they seemingly float a few pixels off the corner of the ledge. This is because the hitboxes are very blocky and don't particularly accommodate organic figures. However, this shouldn't negatively affect gameplay. 
- Sensor Disconnects: If the sensor disconnects, turns off, or has an error, try reconnecting it from scratch.
- Rejoins: If a player is disconnected from the lobby while there are still at least two players in the lobby, they have a small window of time (roughly less than a minute) to click the prompt and rejoin their lobby.
  
  <img width="268" height="242" alt="image" src="https://github.com/user-attachments/assets/f6a5db95-b4bc-4a69-bb83-3f0cd9059aa0" />

- Landing page not loading: Do a hard refresh with Ctrl+Shift+R.
- For more FAQs, see: [Handoff FAQ](../../docs/faq/)





