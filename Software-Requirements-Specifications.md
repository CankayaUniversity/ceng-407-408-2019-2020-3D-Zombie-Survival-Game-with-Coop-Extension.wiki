<p align="center">
  <h1><center>Table of Contents:</center></h1>
</p>



## [1.Introduction](#1-Introduction)
***


* ###   [1.1 Purpose](#11--Purpose)
* ###   [1.2 Scope](#12--Scope)
* ###   [1.3 Definitions, Abbreviations, Acronyms](#13--Definitions-Abbreviations-Acronyms)
* ###   [1.4 References](#14--References)
* ###   [1.5 Overview](#15--Overview)



## [2.Overall Description](#2--Overall--Description)
***

* ###   [2.1 Product Perspective](#21--Product--Perspective)
* ###   [2.2 Product Functions](#22--Product--Functions)
* ###   [2.3 User Characteristics](#23--User--Characteristics)
* ###   [2.4 Constraints](#24--Constraints)
* ###   [2.5 Assumptions and Dependencies](#25--Assumptions-and-Dependencies)
* ###   [2.6 Apportioning of Requirements](#26--Apportioning-of-Requirements)




## [3.Specific-Requirements](#3--Specific-Requirements)
***

* ###   [3.1 External Interface Requirements](#31-External-Interface-Requirements)
* ####   [_`3.1.1 User Interface`_](#311--User-Interface)
* ####   [_`3.1.2 User Hardware Interfaces`_](#312--User-Hardware-interfaces)
* ###   [3.2 Software Interfaces](#32--Software-Interfaces)
* ###   [3.3 Communications Interfaces](#33--Communications-Interfaces)
* ###   [3.4 Performance Requirements](#34--Performance-Requirements)
* ###   [3.5 Safety Requirements](#35--Safety-Requirements)
* ###   [3.6 Software System Attributes](#36--Software-System-Attributes)
* ####   [_`3.6.1 Portability`_](#361--Portability)
* ####   [_`3.6.2 Performance`_](#362--Performance)
* ####   [_`3.6.3 Usability`_](#363--Usabiity)
* ####   [_`3.6.4 Safety Requirements`_](#364--Safety-Requirements)

## [4.Planning](#4--Planning)
***
## [5.References](#5--References)
***

<br><br><br><br><br><br>




## 1. Introduction
***


### _**1.1**_  Purpose

  The purpose of this document is to present a detailed description of the game project ZSG. It will explain the purpose , features ,interfaces what the game will do.This document is intended for users of the software and also potential developers.

### _**1.2**_  Scope


  ZSG is a great survival game where you will have a good time. In this    game, users will fight the with zombies side by side. Users must kill all  zombies to win the survival game otherwise they will not win the it. Finally, I have to say that , if users have a problem , they can ask us thanks to report of issue button.

### _**1.3**_  Definitions, Abbreviations, Acronyms


<img width="678" alt="Screenshot 2021-01-13 at 00 49 52" src="https://user-images.githubusercontent.com/48597722/104378608-51467180-5539-11eb-88ff-0643e97a3a0d.png">


### _**1.4**_  Overview

  The remainder of this document includes two chapters. The second chapter describe topics such as product perspective, product functions.The thirth chapter describe topics such as user interface, functional requirements .

## 2. Overall Description
***


### _**2.1**_  Product  Perspective


3D Zombie Survival game is a game developed with Unity and can be played on Windows and macOS. The game can be played in both ways, single and multiplayer. If the user wants to play single player or multiplayer, they can remark the lobby they created. If the player, win this game, he/she should destroy the tower of zombies.

<p align="center">
<img width="694" alt="Screenshot 2021-01-12 at 22 25 44" src="https://user-images.githubusercontent.com/48597722/104362663-2520f580-5525-11eb-9f32-de8ccbe304bf.png">
</p>

<p align="center">
  <b>Figure 1 - Lobby Screen</b><br>
</p>
<br>

### _**2.2**_  Product  Functions


<img width="612" alt="Screenshot 2021-01-13 at 03 08 06" src="https://user-images.githubusercontent.com/48597722/104389581-dd15c900-554c-11eb-819e-8718be439629.png"> <br>
>* _**`Single Player :`**_  If the player presses this button , the player can start the game alone.


<img width="595" alt="Screenshot 2021-01-13 at 03 08 12" src="https://user-images.githubusercontent.com/48597722/104389585-dedf8c80-554c-11eb-97c0-2f70782adc07.png"> <br> <br>
>* _**`Multi Player :`**_ If the player presses this button , the player can start the game with his friends.

<img width="621" alt="Screenshot 2021-01-13 at 03 08 17" src="https://user-images.githubusercontent.com/48597722/104389586-df782300-554c-11eb-9249-993750635b82.png"> <br>
>* _**`Create Room : `**_  If the player presses the this button, player can create the lobby.


<img width="598" alt="Screenshot 2021-01-13 at 03 08 22" src="https://user-images.githubusercontent.com/48597722/104389589-e010b980-554c-11eb-88c6-62036258126e.png"><br> 
>* _**`Join Random Room :`**_ if the player presses this button, player can join a random room.

<img width="613" alt="Screenshot 2021-01-13 at 03 08 26" src="https://user-images.githubusercontent.com/48597722/104389591-e0a95000-554c-11eb-8778-0e47a9a475f5.png"> <br>
>* _**`Show Room List:`**_ If the player presses the this button, player can show room lists.



<img width="605" alt="Screenshot 2021-01-13 at 03 08 33" src="https://user-images.githubusercontent.com/48597722/104389833-66c59680-554d-11eb-9ed1-896f51113c93.png"> <br>
>* _**`Restart Game:`**_ If the player presses the this button, player can play again to the ZSG.

<img width="623" alt="Screenshot 2021-01-13 at 03 14 26" src="https://user-images.githubusercontent.com/48597722/104389861-780ea300-554d-11eb-87bc-8f5147715d2a.png"> <br>
>* _**`Exit :`**_  If the player presses this button , he/she can exit the game mode.

<br><br>


<p align="center">
  <b> Use Case Diagram </b><br><br>
  <img width="833" alt="Screenshot 2021-01-04 at 03 10 20" src="https://user-images.githubusercontent.com/48597722/103492247-92080180-4e3a-11eb-86e5-cf494cf078f5.png">
</p>


### _**2.3**_  User  Characteristics

The user have to know the Windows and macOS platforms and user should know a little English.

### _**2.4**_  Constraints

The game will not support any platforms other than Windows and macOs.

### _**2.5**_  Assumptions and Dependencies

Unfortunately, the multiplayer cannot play games while the user's internet connection is disabled.

### _**2.6**_  Apportioning of Requirements

The application will be created in multiple versions.


## 3.  Specific Requirements

***
### **3.1**  External Interface Requirements


#### _**`3.1.1  User Interface`**_
The game runs on computers with Windows operating system and macOS operating system, and these systems must have a graphical user interface running on this operating system.

#### _**`3.1.2  User Hardware Interfaces`**_
There is no need for a powerful machine for the game. An average or below average machine with a Windows operating system is enough.

###   **3.2**  Software Interfaces
Since the game is built for Windows and macOS, the most important software requirement is the Windows and macOS operating system. Apart from that, the game was built with the Unity game engine, and character movements and interactions in the game were provided with Unity.
###   **3.3**  Communications Interfaces
A wired or wireless internet connection is required to enable different devices to communicate with each other.
###   **3.4**  Performance Requirements
For an ideal gaming experience, the number of frames per second should be over 30.
###   **3.5**  Safety Requirements
Long-term computer use can negatively affect users' lives.
###   **3.6**  Software System Attributes

#### _**`3.6.1  Portability`**_
* The game can be played on Windows and macOS operating systems, the current system must be at least Windows 7, 8 or 10 and OS X 10.5 Leopard (Chablis).

* Many computers with Windows and macOS operating system can run this game.


#### _**`3.6.2  Performance`**_
* The game frame rate should be no more than 100 frames per second.

#### _**`3.6.3  Usability`**_
* The game must be designed as playable.
* The game must be ready for co-op play.
* The user should be able to get the game ready to play within two minutes.
* The user can wait a few minutes while the game is loading.
* The user can experience computer contractions during the game, he/she should decrease the graphic quality of game


#### _**`3.6.4  Safety Requirements`**_
* You should not play the game for a long time so that it does not affect your eye health badly.

## 4.  Planning
***
<img width="673" alt="Screenshot 2021-01-13 at 00 12 33" src="https://user-images.githubusercontent.com/48597722/104375280-286fad80-5534-11eb-9307-d4ec5e692592.png">


## 5.  References
***
<b>(1)</b> Unity3D Machine Learning
<br> <br>
<i><u> https://unity3d.com/machine-learning</u></i>
<br> <br>

<b>(2)</b> Unity Documentation
<br> <br>
<i><u> https://docs.unity3d.com/ </u></i>
<br> <br>

<b>(3)</b> Dolon H.(2019, Mar 21) The Ultimate Beginners Guide To Game Development In Unity. Medium.
<br> <br>
<i><u> https://medium.com/free-code-camp/the-ultimate-beginners-guide-to-game-development-in-unity-f9bfe972c2b5</i>
<br> <br>

<b>(4)</b> Mixamo
<br> <br>
<i><u> https://www.mixamo.com/#/ </u></i>
<br><br>

<b>(5)</b> Mustafa AKKUZU.  “Udemy”.  Unity C# . y.y. 04 April 2020. Web. 12 March 2020.
<br> <br> <br>



