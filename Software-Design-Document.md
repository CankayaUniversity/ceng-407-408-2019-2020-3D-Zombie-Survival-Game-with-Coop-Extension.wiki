<p align="center">
  <h1><center>Table of Contents:</center></h1>
</p>


## [1.Introduction](#1-Introduction)
***

* ###   [1.1 Purpose](#11--Purpose)
* ###   [1.2 Glossary](#12--Glossary)
* ###   [1.3 Intended Audience](#13--Intended-Audience)
* ###   [1.4 Motivation](#14--Motivation)


***

## [2.DESIGN OVERVIEW](#2-DESIGN-OVERVIEW)
***
* ###   [2.1 System Design Approach](#21--System-Design-Approach)
* ###   [2.2 Used Technologies](#22--Used-Technologies)
* ###   [2.3 Architecture Design of Simulation](#23--Architecture-Design-of-Simulation)

>* ####   [2.3.1 Class Diagram](#231--Class-Diagram)
>* ####   [2.3.2 Activity Diagram](#232--Activity-Diagram)
>* ####   [2.3.3 Play Menu](#233--Play-Menu)
>* ####   [2.3.4 Options Menu](#234--Options-Menu)


## [3.EXTERNAL INTERFACE REQUIREMENTS](#3-EXTERNAL-INTERFACE-REQUIREMENTS)
***

* ###   [3.1 Hardware Interfaces](#31--Hardware-Interfaces)
* ###   [3.2 Software Interfaces](#32--Software-Interfaces)
* ###   [3.3 Communications Interfaces](#33--Communications-Interfaces)
* ###   [3.4 Performance Requirements](#34--Performance-Requirements)
* ###   [3.5 Performance](#35--Performance)



## [4.ENVIRONMENT](#4-ENVIRONMENT)
***
* ###   [4.1 Modelling Environment](#41--Modelling-Environment)

## [5.CONCLUSION](#5-CONCLUSION)






## 1. Introduction
***

### _**1.1**_  Purpose

**The notion of 3D Survival Games let’s users experience real world cooperation to survive among zombies and types of first person shooter mechanics.The Purpose of this document is guiding to users throughout the development phase of the 3D Survival Games and enable users to look at producer’s point of view. Also document designed to fulfill the reqirements of the Software Requiremnts Specification.**

### _**1.2**_  Glossary
![sddd](https://user-images.githubusercontent.com/48597722/80727937-04d41680-8b0f-11ea-958a-858912e94f43.PNG)

### _**1.3**_  Intended Audience
**3D Survival Games is recommended for over 13s.**
### _**1.4**_  Motivation
**As a group of 3 member senior students, our motivation was our love to developing games, artificial intelligence and to machine learning. In this project , as a group we tried to find and satisfied those who interested in playing apocalyptic  games.**

## 2. DESIGN OVERVIEW
***
### _**2.1**_  System Design Approach
**We split our main work to finish and catch the due date on time.We followed our schedule and never skip Group Meetups.We test our Works right after we finish them.Our group friends made meetings on Discord every week 2 or 3 times in Corona times.**
## _**2.2**_  Used Technologies
**3D Survival Games made and developed with Unity.Our target plaforms has always been Windows.In future we will try to develop same game to Android and IOS or maybe even for Harmony OS with same mechanics and Dynamics.Language is mostly C#.**
## _**2.3**_  Architecture Design of Simulation
**Gamers can play multi,single or cooperation modes.Every player will have his/her own score and they will be able to see others score.There will be Tournaments and revards.**
### _**2.3.1**_  Class Diagram
<img width="1042" alt="Screenshot 2021-01-11 at 22 41 48" src="https://user-images.githubusercontent.com/48597722/104230194-4e2a8300-545e-11eb-99d3-1be0fda63fc2.png">

### _**2.3.2**_  Activity Diagram
<img width="699" alt="Screenshot 2021-01-11 at 23 05 01" src="https://user-images.githubusercontent.com/48597722/104232564-96977000-5461-11eb-911b-8ba45b6ee3ae.png">

### _**2.3.3**_  Play Menu
**Summary: User interact menu.In this menu player can select guns and maps.**

**Actor: Player**

**Precondition: The Game must be on the run.**

**Basic Sequence:**

**1.	Player runs the game**

**2.	Player selects in game guns**

**3.	Player selects map**

**4.	Player can acces main menu in game**

**5.	Game can start by pressing play button**
**Exception:**
**Multiplayer error due to cellular data or another external factor.**
**Post Conditions: None**
**Priority: High**


**Exception: Multiplayer error due to cellular data or another external factor.**

**Post Conditions: None**

**Priority: High**

### _**2.3.4**_  Options Menu

**Summary:User can start,pause,exit and continue and change settings.**

**1.	Player can pause the game.**

**2.	Player can continue the game.**

**3.	Player can change settings.**

**4.	Player can exit the game.**

**No exceptions**

**Priority:Low**

## 3. EXTERNAL INTERFACE REQUIREMENTS

### _**3.1**_  Hardware Interfaces
**Users that  want to play 3D Survival Games needs at least 2 GB of RAM,2 CPU’s and internet connection.**
### _**3.2**_  Software Interfaces
**For a better game experience we recommend a well builded computer.**
### _**3.3**_  Communications Interfaces
**Player doesn’t need internet connection in SinglePlayer Mode.Mandatory in Multiplayer and Coop mode.**
### _**3.4**_  Performance Requirements
**Internet speed is very important for MultiPlayer modes.**
### _**3.5**_  Performance
**Performance is based on the computer you have and the internet connection.**
## 4. ENVIRONMENT
### _**4.1**_  Modelling Environment
**The environment of 3D Survival Games will be developed by Unity3D and will contain certain tools from Unity Asset Store.Environmental design of 3D Survival Games contain some adult contents so the game is for 13s or older.Recommended Objects for game will be taken from Unity’s Asset store.**
## 5. CONCLUSION
**This document contains detailed information about our game.By only looking at this documentation we can understand software requirments , internet connection requirments, hardware requirments to have an enjoyable time.**












