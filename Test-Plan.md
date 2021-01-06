
# 1.  Introduction
------

## 1.1  Version Control
<img width="706" alt="Screenshot 2021-01-03 at 22 54 44" src="https://user-images.githubusercontent.com/48597722/103487549-5b6cbf80-4e17-11eb-9783-5096e5734cd6.png">

## 1.2  Overview

People that Zombie Survival Game players will test concepts such as game buttons, sound level, graphics, objects, usability etc.

## 1.3  Scope
The test plan document includes use cases, test cases and test design features.

## 1.4  Terminology

<img width="469" alt="Screenshot 2021-01-04 at 00 33 02" src="https://user-images.githubusercontent.com/48597722/103489387-3b43fd00-4e25-11eb-93ef-132f68764825.png">


# 2.  FEATURES TO BE TESTED
-------
This section elicitors a list of all the main features to be tested and a brief explanation.There will be TDS(Test Design Specification) added  at the end of this document for each major feature.


## _2.1  Graphical User Interface (GUI)_
Graphical User Interface splits used in our project. We separated the GUI to seven parts as Create Room, Show Room List,Join Random Room, Single Player Mode, and finally Multi Player Mode.


## _2.2  Create Room(CRM)_
This part contains test scenarios and test plans for CRM. Create Room contains two separate buttons that is called cancel and create room. Testing of these functions will be performed by the users while playing the game.Testing of this requirement will be included later in this document.

## _2.3  Show Room List(SRL)_
This part include test cases and test plans for SRL. The Show Room List shows rooms created by users. Testing of this function is expected to be done by users using this buttons.

## _2.4  Join Random Room (JRR)_
This part contains test scenarios and test plans for JRR.Players who playing the Zombie Survival Game by means of Join Random Room button, they can join a room the way that random. Testing of this function is expected to be done by users using this buttons.

## _2.5  Single Player Mode (SPM)_
This part contains test cases and test plans for SPM. Thanks to the single player button, users can play the Zombie Survival Game alone whenever they want. Testing of this function is expected to be done by users using this function.

## _2.6  Multi Player Mode (MPM)_
This part contains test cases and test plans for SPM. Thanks to the multi player button, users can play the Zombie Survival Game with his/her friends whenever they want. Testing of this function is expected to be done by users using this function.


# 3.  ITEM PASS/FAIL CRITERIA
-------

## 3.1  _Exit Criteria_

<b><li>99.7% of test scenario are executed</li>

<b><li>99.5% of test cases have passed</li>

<b><li>All High and Medium Priority test cases have passed</li>

# 4.  REFERENCES
------

<b>(1)</b> 829-1998 — IEEE Standard for Software Test Documentation. 1998. doi:10.1109/IEEESTD.1998.88820. ISBN 0-7381-1443-X.

<b>(2)</b> 829-1983 — IEEE Standard for Software Test Documentation. 1983. doi:10.1109/IEEESTD.1983.81615. ISBN 0-7381-1444-8.

<b>(3)</b> 1008-1987 - IEEE Standard for Software Unit Testing. 1986. doi:10.1109/IEEESTD.1986.81001. ISBN 0-7381-0400-0.

# 5.  TEST DESIGN SPECIFICATIONS
------

## _5.1  Graphical User Interface (GUI)_

### _`5.1.1  Features to be tested`_


####  _`5.1.1.1  Login Button (GUI.LGN_BTN)`_

When the user enters any name and clicks the login button, he/she goes to the main menu.

####  _`5.1.1.2  Create Room Button (GUI.CRM_BTN)`_

By clicking the create room button, the user can create lobby.

####  _`5.1.1.3  Join Random Room Button (GUI.JRR_BTN)`_

By clicking the join random room button, the user can join random lobby.

####  _`5.1.1.4  Show Room List Button (GUI.SRL_BTN)`_

By clicking the Showroom list button, the user can show lobbies created by other users.,

####  _`5.1.1.5  Cancel Button (GUI.CCL_BTN)`_

The user can exit the lobby he/she has set up or entered by clicking the cancel button.

####  _`5.1.1.6 Music On/Off Button (GUI.MONF_BTN)`_
Player clicks the Music On/Off button and turns the music off and on

####  _`5.1.1.7 Start Game (GUI.STR_BUTTON)`_
The user clicks the Start Game button and the game will be start.

####  _`5.1.1.8 Leave Game (GUI.LEV_BUTTON)`_
If the user clicks the leave game button, he/she will leave the game.

####  _`5.1.1.9  Single Player (GUI.SPR_EDT)`_

The player who wants to single player game , enters the 1 in edit text that is called 'Max Players' .

####  _`5.1.1.10  Multi Player  (GUI.MPR_EDT)`_

The player who wants to multiplayer game , enters the least 2 into edit text that is called 'Max Players'.


### _`5.1.2  Test Cases`_


<img width="607" alt="Screenshot 2021-01-05 at 21 19 24" src="https://user-images.githubusercontent.com/48597722/103684205-42414b80-4f9c-11eb-8443-e604b3208829.png"> <br>

<img width="610" alt="Screenshot 2021-01-05 at 21 31 56" src="https://user-images.githubusercontent.com/48597722/103685022-8d0f9300-4f9d-11eb-9776-34bf34c92a78.png"><br>


<img width="606" alt="Screenshot 2021-01-05 at 21 20 46" src="https://user-images.githubusercontent.com/48597722/103684303-6c930900-4f9c-11eb-881b-6f046489441b.png">


## 5.2  Single Player (SPL)



### _`5.2.1  Subfeatures to be tested`_

#### _`5.2.1.1. Explore Map (SPL.EXM)`_

The player can explore the scene also the player can navigate the map and use weapons.

<img width="655" alt="Screenshot 2021-01-05 at 22 46 13" src="https://user-images.githubusercontent.com/48597722/103691909-0d3af600-4fa8-11eb-9f5c-a0286c8f2502.png">


## 5.3  Multi Player (MPL)

### _`5.3.1  Subfeatures to be tested`_

#### _`5.3.1.1. Explore Map (MPL.EXM)`_

The player can explore the scene also the player can navigate the map and use weapons.

<img width="656" alt="Screenshot 2021-01-05 at 22 47 20" src="https://user-images.githubusercontent.com/48597722/103691942-19bf4e80-4fa8-11eb-818f-c8d0e9f6a332.png">

# 6. Detailed Test Cases

## 6.1 GUI.LGN_BTN
## 6.1 GUI.LGN_BTN
## 6.1 GUI.LGN_BTN
## 6.1 GUI.LGN_BTN
## 6.1 GUI.LGN_BTN