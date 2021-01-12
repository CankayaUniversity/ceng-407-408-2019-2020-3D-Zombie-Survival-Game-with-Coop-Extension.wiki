<p align="center">
  <h1><center>Table of Contents:</center></h1>
</p>


## [1.Introduction](#1-Introduction)
***

>* ###   [1.1 Purpose](#11--Purpose)
>* ###   [1.2 Glossary](#12--Glossary)
>* ###   [1.3 Intended Audience](#13--Intended-Audience)
>* ###   [1.4 Motivation](#14--Motivation)


***

## [2.DESIGN OVERVIEW](#2-DESIGN-OVERVIEW)
***
>* ###   [2.1 System Design Approach](#21--System-Design-Approach)
>* ###   [2.2 Used Technologies](#22--Used-Technologies)
>* ###   [2.3 Architecture Design of Simulation](#23--Architecture-Design-of-Simulation)

>>* ####   [2.3.1 Class Diagram](#231--Class-Diagram)
>>* ####   [2.3.2 Activity Diagram](#232--Activity-Diagram)
>>* ####   [2.3.3 Play Menu](#233--Play-Menu)
>>* ####   [2.3.4 Options Menu](#234--Options-Menu)

***
## [3.EXTERNAL INTERFACE REQUIREMENTS](#3-EXTERNAL-INTERFACE-REQUIREMENTS)
***

>* ###   [3.1 Hardware Interfaces](#31--Hardware-Interfaces)
>* ###   [3.2 Software Interfaces](#32--Software-Interfaces)
>* ###   [3.3 Communications Interfaces](#33--Communications-Interfaces)
>* ###   [3.4 Performance Requirements](#34--Performance-Requirements)
>* ###   [3.5 Performance](#35--Performance)
***


## [4.ENVIRONMENT](#4-ENVIRONMENT)
***
>* ###   [4.1 Modelling Environment](#41--Modelling-Environment)
***
## [5.CONCLUSION](#5-CONCLUSION)
***
<br><br><br>

## 1. Introduction
***

> ### _**1.1**_  Purpose

The notion of 3D Survival Games let’s users experience real world cooperation to survive among zombies and types of first person shooter mechanics.The Purpose of this document is guiding to users throughout the development phase of the 3D Survival Games and enable users to look at producer’s point of view. Also document designed to fulfill the reqirements of the Software Requiremnts Specification. <br>

> ### _**1.2**_  Glossary
<img width="511" alt="Screenshot 2021-01-12 at 18 47 53" src="https://user-images.githubusercontent.com/48597722/104337579-b5037700-5506-11eb-9e4e-2d85c92053dc.png"> <br>

> ### _**1.3**_  Intended Audience
3D Survival Games is recommended for over 13s.
> ### _**1.4**_  Motivation
As a group of 3 member senior students, our motivation was our love to developing games, artificial intelligence and to machine learning. In this project , as a group we tried to find and satisfied those who interested in playing apocalyptic games. <br>

## 2. DESIGN OVERVIEW
***
> ### _**2.1**_  System Design Approach
We split our main work to finish and catch the due date on time. We followed our schedule and never skip group meetups. We test our Works right after we finish them.Our group friends made meetings on Discord every week 2 or 3 times in corona times.

> ### _**2.2**_  Used Technologies
3D Survival Games made and developed with Unity.Our target plaforms has always been Windows.In future we will try to develop same game to Android and IOS or maybe even for Harmony OS with same mechanics and Dynamics.Language is mostly C#.

> ### _**2.3**_  Architecture Design of Simulation
Gamers can play multi, single or cooperation modes.

>>* ### _**2.3.1**_  Class Diagram
<img width="1042" alt="Screenshot 2021-01-11 at 22 41 48" src="https://user-images.githubusercontent.com/48597722/104230194-4e2a8300-545e-11eb-99d3-1be0fda63fc2.png">
<br> 

>>* ### _**2.3.2**_  Activity Diagram
<img width="699" alt="Screenshot 2021-01-11 at 23 05 01" src="https://user-images.githubusercontent.com/48597722/104232564-96977000-5461-11eb-911b-8ba45b6ee3ae.png">
<br>

>> ### _**2.3.3**_  Play Menu
<b>Summary:</b> User interact menu.In this menu, the player can create room, join random room and show room list.

<b>Actor:</b> Player

<b>Precondition:</b> The Game must be on the run.

<b>Basic Sequence:</b>

>*  1. <b>The player creates the room </b>

>*  2. <b>The player joins random room</b>

>*  3.  **The player shows list rooms**

**Exception:** Multiplayer error due to cellular data or another external factor.

**Post Conditions:** None

**Priority:** High
<br>

>> ### _**2.3.4**_  Main Menu

<b>Summary:</b> User can start, pause, create and show.

>* 1.   <b>The player can start the game.</b> 

>* 2.   <b>The player can create a room.</b>

>* 3.   <b>The player can show the other rooms.</b>

>* 4.   <b>The player can play games in single player mode.</b>

>* 5.	<b>The player can play games in multi player mode.

>* 6.	**The player can exit the game.**
<br>

<b>Priority:</b> Low <br>

## 3. EXTERNAL INTERFACE REQUIREMENTS

> ### _**3.1**_  Hardware Interfaces
Users that  want to play 3D Survival Games needs at least 2 GB of RAM,2 CPU’s and internet connection.
> ### _**3.2**_  Software Interfaces
For a better game experience we recommend a well builded computer.
> ### _**3.3**_  Communications Interfaces
Player doesn’t need internet connection in SinglePlayer Mode.Mandatory in Multiplayer and Coop mode.
> ### _**3.4**_  Performance Requirements
Internet speed is very important for MultiPlayer modes.
> ### _**3.5**_  Performance
Performance is based on the computer you have and the internet connection. <br>
## 4. ENVIRONMENT
> ### _**4.1**_  Modelling Environment
The environment of 3D Survival Games will be developed by Unity3D and will contain certain tools from Unity Asset Store.Environmental design of 3D Survival Games contain some adult contents so the game is for 13s or older.Recommended Objects for game will be taken from Unity’s Asset store. <br>

<p align="center">
  <img width="257" alt="Screenshot_2021-01-12_at_17 34 37-removebg-preview" src="https://user-images.githubusercontent.com/48597722/104339275-78387f80-5508-11eb-9e3f-13c23b170c72.png">
</p>
<p align="center">
 <p align="center">
  <b>Figure 1 - Stone</b><br>  
</p>
</p>
<br>

<p align="center">
 <img width="254" alt="Screenshot_2021-01-12_at_17 35 01-removebg-preview" src="https://user-images.githubusercontent.com/48597722/104339281-7a9ad980-5508-11eb-9efd-183b76b64a06.png"> 
</p>
<p align="center">
 <p align="center">
  <b>Figure 2 - Traffic Light Pole</b><br>  
</p>
</p>
<br>


<p align="center">
 <img width="323" alt="Screenshot_2021-01-12_at_17 35 38-removebg-preview" src="https://user-images.githubusercontent.com/48597722/104339284-7b337000-5508-11eb-81a8-c07f20686338.png"> 
</p>
<p align="center">
 <p align="center">
  <b>Figure 3 - Waste </b><br>  
</p>
</p>
<br>

<p align="center">
<img width="397" alt="Screenshot_2021-01-12_at_17 36 26-removebg-preview" src="https://user-images.githubusercontent.com/48597722/104339286-7c649d00-5508-11eb-971f-e0c4d7bbd413.png">
</p>
<p align="center">
 <p align="center">
  <b>Figure 4 - Car</b><br>  
</p>
</p>
<br>


<p align="center">
<img width="226" alt="Screenshot_2021-01-12_at_17 37 00-removebg-preview" src="https://user-images.githubusercontent.com/48597722/104339291-7cfd3380-5508-11eb-87ae-65dc36982a97.png">
</p>
<p align="center">
 <p align="center">
  <b>Figure 5 - Building</b><br>  
</p>
</p>
<br>

<p align="center">
<img width="379" alt="Screenshot_2021-01-12_at_17 37 39-removebg-preview" src="https://user-images.githubusercontent.com/48597722/104339302-7ec6f700-5508-11eb-9d51-d5d6a245e722.png"> <br> 
</p>
<p align="center">
 <p align="center">
  <b>Figure 6 - Jeep</b><br>  
</p>
</p>
<br>



## 5. CONCLUSION
This document contains detailed information about our game.By only looking at this documentation we can understand software requirments , internet connection requirements, hardware requirements to have an enjoyable time.












