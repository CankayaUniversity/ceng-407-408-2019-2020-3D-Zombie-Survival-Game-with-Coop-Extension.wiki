# Table Contents
-----

* ## [1.INTRODUCTION](#1--INTRODUCTION)
> * ### [1.2 Overview](#12--Overview)
>* ### [1.3 Scope](#13--Scope)
>* ### [1.4 Terminology](#14--Terminology)
* ## [2.FEATURES TO BE TESTED](#2--FEATURES-TO-BE-TESTED)
>* ### [2.1 Graphical User Interface (GUI)](#21--Graphical-User-Interface-GUI)
>* ### [2.2 Create Room (CRM)](#22--Create-Room-CRM)
>* ### [2.3 Show Room List(SRL)](#23--Show-Room-List-SRL)
>* ### [2.4 Join Random Room (JRR)](#24--Join-Random-Room-JRR)
>* ### [2.5 Single Player Mode (SPM)](#25--Single-Player-Mode-SPM)
>* ### [2.6 Multi Player Mode (MPM)](#26--Multi-Player-Mode-MPM)
* ## [3. ITEM PASS/FAIL CRITERIA](#3--ITEM-PASS/FAIL-CRITERIA)
>* ### [3.1 Exit Criteria](#31--Exit-Criteria)
* ## [4. REFERENCES](#4--REFERENCES)
* ## [5. TEST DESIGN SPECIFICATIONS](#5--TEST-DESIGN-SPECIFICATIONS)
>* ### [5.1 Graphical User Interface (GUI)](#51--Graphical-User-Interface-GUI)
>>* #### [_`5.1.1 Features to be tested`_](#511--Features-to-be-tested)
>>>* ##### [_`5.1.1.1 Login Button (GUI.LGN_BTN)`_](#5111--Login-Button-GUILGN_BTN)
>>>* ##### [_`5.1.1.2 Create Room Button (GUI.CRM_BTN)`_](#5112--Create-Room-Button-GUICRM_BTN)
>>>* ##### [_`5.1.1.3 Join Random Room Button (GUI.JRR_BTN)`_](#5113--Join-Random-Room-Button-GUIJRR_BTN)
>>>* ##### [_`5.1.1.4 Show Room List Button (GUI.SRL_BTN)`_](#5114--Show-Room-List-Button-GUISRL_BTN)
>>>* ##### [_`5.1.1.5 Cancel Button (GUI.CCL_BTN)`_](#5115--Cancel-Button-GUICCL_BTN)
>>>* ##### [_`5.1.1.6 Music On/Off Button (GUI.MONF_BTN)`_](#5116--Music-On/Off-Button-(GUI.MONF_BTN))
>>>* ##### [_`5.1.1.7 Start Game (GUI.STR_BTN)`_](#5117--Start-Game-GUISTR_BTN)
>>>* ##### [_`5.1.1.8 Leave Game (GUI.LEV_BTN)`_](#5118--Leave-Game-GUILEV_BTN)
>>>* ##### [_`5.1.1.9 Single Player (GUI.SPR_EDT)`_](#5119--Single-Player-GUISPR_EDT)
>>>* ##### [_`5.1.1.10 Multi Player (GUI.MPR_EDT)`_](#51110--Multi-Player-GUIMPR_EDT)
>>* #### [_`5.1.2 Test Cases`_](#512--Test-Cases)
>* ## [5.2 Single Player (SPL)](#52--Single-Player-SPL)
>>* ### [_`5.2.1 Subfeatures to be tested`_](#521-Subfeatures-to-be-tested)
>>>* #### [_`5.2.1.1. Explore Map (SPL.EXM)`_](#5211--Explore-Map-SPLEXM)
>* ## [5.3 Multi Player (MPL)](#52--Multi-Player-MPL)
>>* ### [_`5.3.1 Subfeatures to be tested`_](#531-Subfeatures-to-be-tested)
>>>* ####  [_`5.3.1.1 Explore Map (MPL.EXM)`_](#531-Explore-Map-MPLEXM)
>* # [6. Detailed Test Cases](6--Detailed-Test-Cases)
>>* ## [6.1 GUI.LGN_BTN](#61--GUILGN_BTN)
>>* ## [6.2 GUI.CRM_BTN](#62--GUICRM_BTN)
>>* ## [6.3 GUI.JRR_BTN](#63--GUILJRR_BTN)
>>* ## [6.4 GUI.SRL_BTN](#64--GUISRL_BTN)
>>* ## [6.5 GUI.CCL_BTN](#65--GUICCL_BTN)
>>* ## [6.6 GUI.MONG_BTN](#66--GUIMONF_BTN)
>>* ## [6.7 GUI.STR_BTN](#67--GUISTR_BTN)
>>* ## [6.8 GUI.LEV_EDT](#68--GUILEV_BTN)
>>* ## [6.9 GUI.SPR_EDT](#69--GUISPR_EDT)
>>* ## [6.10 GUI.MPR_EDT](#610--GUIMPR_EDT)
>>* ## [6.11 SPL.EXM_01](#611--SPLEXM_01)
>>* ## [6.12 SPL.EXM_02](#612--SPLEXM_02)
>>* ## [6.13 SPL.EXM_03](#613--SPLEXM_03)
>>* ## [6.14 SPL.EXM_04](#614--SPLEXM_04)
>>* ## [6.15 SPL.EXM_05](#615--SPLEXM_05)
>>* ## [6.16 SPL.EXM_06](#616--SPLEXM_06)
>>* ## [6.17 SPL.EXM_07](#617--SPLEXM_07)
>>* ## [6.18 SPL.EXM_08](#618--SPLEXM_08)
>>* ## [6.19 SPL.EXM_09](#619--SPLEXM_09)
>>* ## [6.20 SPL.EXM_10](#620--SPLEXM_10)
>>* ## [6.21 SPL.EXM_11](#621--SPLEXM_11)
>>* ## [6.22 SPL.EXM_12](#622--SPLEXM_12)
>>* ## [6.23 MPL.EXM_01](#623--MPLEXM_01)
>>* ## [6.24 MPL.EXM_02](#624--MPLEXM_02)
>>* ## [6.25 MPL.EXM_03](#625--MPLEXM_03)
>>* ## [6.26 MPL.EXM_04](#626--MPLEXM_04)
>>* ## [6.27 MPL.EXM_05](#627--MPLEXM_05)
>>* ## [6.28 MPL.EXM_06](#628--MPLEXM_06)
>>* ## [6.29 MPL.EXM_07](#629--MPLEXM_07)
>>* ## [6.30 MPL.EXM_08](#630--MPLEXM_08)
>>* ## [6.31 MPL.EXM_09](#631--MPLEXM_09)
>>* ## [6.32 MPL.EXM_10](#632--MPLEXM_10)
>>* ## [6.33 MPL.EXM_11](#633--MPLEXM_11)
>>* ## [6.34 MPL.EXM_12](#634--MPLEXM_12)

>* # [7.Summary of Test Results](#7--Summary-of-Test-Results)

# 1.  INTRODUCTION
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


## _2.2  Create Room (CRM)_
This part contains test scenarios and test plans for CRM. Create Room contains two separate buttons that is called cancel and create room. Testing of these functions will be performed by the users while playing the game.Testing of this requirement will be included later in this document.

## _2.3  Show Room List (SRL)_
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

####  _`5.1.1.7 Start Game (GUI.STR_BTN)`_
The user clicks the Start Game button and the game will be start.

####  _`5.1.1.8 Leave Game (GUI.LEV_BTN)`_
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

#### _`5.2.1.1  Explore Map (SPL.EXM)`_

The player can explore the scene also the player can navigate the map and use weapons.

<img width="655" alt="Screenshot 2021-01-05 at 22 46 13" src="https://user-images.githubusercontent.com/48597722/103691909-0d3af600-4fa8-11eb-9f5c-a0286c8f2502.png">


## 5.3  Multi Player (MPL)

### _`5.3.1  Subfeatures to be tested`_

#### _`5.3.1.1  Explore Map (MPL.EXM)`_

The player can explore the scene also the player can navigate the map and use weapons.

<img width="656" alt="Screenshot 2021-01-05 at 22 47 20" src="https://user-images.githubusercontent.com/48597722/103691942-19bf4e80-4fa8-11eb-818f-c8d0e9f6a332.png">

# 6.  Detailed Test Cases

## 6.1  GUI.LGN_BTN
<img width="665" alt="test1" src="https://user-images.githubusercontent.com/48597722/103775802-9fdaa400-503f-11eb-8f2d-70b838d16eb2.png">

## 6.2  GUI.CRM_BTN
<img width="666" alt="test2" src="https://user-images.githubusercontent.com/48597722/103775810-a1a46780-503f-11eb-8ff7-07d0bd032ee8.png">

## 6.3  GUI.JRR_BTN
<img width="664" alt="Test3" src="https://user-images.githubusercontent.com/48597722/103775811-a23cfe00-503f-11eb-9b04-6b2d8d53f3fb.png">

## 6.4  GUI.SRL_BTN
<img width="664" alt="Test4" src="https://user-images.githubusercontent.com/48597722/103775812-a2d59480-503f-11eb-9c01-17da4f69ede8.png">

## 6.5  GUI.CCL_BTN
<img width="671" alt="Test5" src="https://user-images.githubusercontent.com/48597722/103775813-a36e2b00-503f-11eb-909b-f2eee1c4662c.png">

## 6.6  GUI.MONF_BTN
<img width="664" alt="Test6" src="https://user-images.githubusercontent.com/48597722/103775814-a406c180-503f-11eb-9c1d-8ffca3c8d001.png">

## 6.7  GUI.STR_BTN
<img width="667" alt="test7" src="https://user-images.githubusercontent.com/48597722/103775815-a49f5800-503f-11eb-9ce0-86473626bfff.png">

## 6.8  GUI.LEV_BTN
<img width="665" alt="test8" src="https://user-images.githubusercontent.com/48597722/103775819-a537ee80-503f-11eb-86d8-3433ddc0787a.png">

## 6.9  GUI.SPR_EDT
<img width="663" alt="test9" src="https://user-images.githubusercontent.com/48597722/103775821-a5d08500-503f-11eb-9438-bedc3cd196ae.png">

## 6.10  GUI.MPR_EDT
<img width="667" alt="test10" src="https://user-images.githubusercontent.com/48597722/103775822-a5d08500-503f-11eb-9638-b5e3da383a06.png">

## 6.11  SPL.EXM_01
<img width="660" alt="test11" src="https://user-images.githubusercontent.com/48597722/103775823-a6691b80-503f-11eb-811e-acce0bd68fff.png">

## 6.12  SPL.EXM_02
<img width="664" alt="test12" src="https://user-images.githubusercontent.com/48597722/103775825-a701b200-503f-11eb-862f-1fba0fb45e65.png">


## 6.13  SPL.EXM_03
<img width="662" alt="test13" src="https://user-images.githubusercontent.com/48597722/103775828-a701b200-503f-11eb-93ac-1b2479f43c41.png">

## 6.14  SPL.EXM_04
<img width="658" alt="test14" src="https://user-images.githubusercontent.com/48597722/103775832-a79a4880-503f-11eb-8d11-2aabbf2811dd.png">

## 6.15  SPL.EXM_05
<img width="663" alt="test15" src="https://user-images.githubusercontent.com/48597722/103775834-a79a4880-503f-11eb-93e4-ca48f46447bc.png">

## 6.16  SPL.EXM_06
<img width="659" alt="test16" src="https://user-images.githubusercontent.com/48597722/103775835-a832df00-503f-11eb-9174-b78eb1d4350c.png">

## 6.17  SPL.EXM_07
<img width="663" alt="test17" src="https://user-images.githubusercontent.com/48597722/103775837-a832df00-503f-11eb-8098-b651df69c657.png">

## 6.18  SPL.EXM_08
<img width="661" alt="test18" src="https://user-images.githubusercontent.com/48597722/103775839-a8cb7580-503f-11eb-87f5-15e8ce651917.png">

## 6.19  SPL.EXM_09
<img width="660" alt="test19" src="https://user-images.githubusercontent.com/48597722/103775840-a8cb7580-503f-11eb-86e9-985f9b828ad4.png">

## 6.20  SPL.EXM_10
<img width="660" alt="test20" src="https://user-images.githubusercontent.com/48597722/103775841-a9640c00-503f-11eb-852b-63b0e89d4c2c.png">

## 6.21  SPL.EXM_11
<img width="658" alt="test21" src="https://user-images.githubusercontent.com/48597722/103775843-a9640c00-503f-11eb-9510-d53900dd497d.png">

## 6.22  SPL.EXM_12
<img width="657" alt="test22" src="https://user-images.githubusercontent.com/48597722/103775847-a9fca280-503f-11eb-87d2-795072fd3089.png">

## 6.23  MPL.EXM_01
<img width="660" alt="test23" src="https://user-images.githubusercontent.com/48597722/103775848-a9fca280-503f-11eb-81c0-192cf439e017.png">

## 6.24  MPL.EXM_02
<img width="658" alt="test24" src="https://user-images.githubusercontent.com/48597722/103775849-a9fca280-503f-11eb-8d31-113b43a446c8.png">

## 6.25  MPL.EXM_03
<img width="656" alt="test25" src="https://user-images.githubusercontent.com/48597722/103775850-aa953900-503f-11eb-8c6c-9e52debae07a.png">

## 6.26  MPL.EXM_04
<img width="659" alt="test26" src="https://user-images.githubusercontent.com/48597722/103775851-aa953900-503f-11eb-9428-dfefbbcdcfed.png">

## 6.27  MPL.EXM_05
<img width="660" alt="test27" src="https://user-images.githubusercontent.com/48597722/103775852-ab2dcf80-503f-11eb-896b-f1913dfffce6.png">

## 6.28  MPL.EXM_06
<img width="658" alt="test28" src="https://user-images.githubusercontent.com/48597722/103775854-ab2dcf80-503f-11eb-99c3-b3dec863e0fd.png">

## 6.29  MPL.EXM_07
<img width="655" alt="test29" src="https://user-images.githubusercontent.com/48597722/103775855-abc66600-503f-11eb-8483-6e90f6bcfd92.png">

## 6.30  MPL.EXM_08
<img width="651" alt="test30" src="https://user-images.githubusercontent.com/48597722/103775857-abc66600-503f-11eb-8994-470aca14435a.png">

## 6.31  MPL.EXM_09
<img width="652" alt="test31" src="https://user-images.githubusercontent.com/48597722/103775858-ac5efc80-503f-11eb-8147-424130055edc.png">

## 6.32  MPL.EXM_10
<img width="652" alt="test32" src="https://user-images.githubusercontent.com/48597722/103775859-ac5efc80-503f-11eb-8992-eefe07ea459c.png">

## 6.33  MPL.EXM_11
<img width="654" alt="test33" src="https://user-images.githubusercontent.com/48597722/103775860-acf79300-503f-11eb-9f06-6fd61d7edce1.png">

## 6.34  MPL.EXM_12
<img width="654" alt="test34" src="https://user-images.githubusercontent.com/48597722/103775862-acf79300-503f-11eb-8b39-62e7a3ff4b57.png">


# 7.  Summary of Test Results
All cases executed and passed.