<ins>Welcome to the Official **archOS User Manual**.</ins><br>
Here you will find all the info you need to make the best out of your archOS experience. _**This guide is based on v0.8.92**_
> All the screenshots found here were taken on a Windows 11 CMD. Font Size, Spacing and Style may vary.<br>

### Symbol Meanings
<table class="tg"><thead>
  <tr>
    <th class="tg-j1i3">Symbol</th>
    <th class="tg-j1i3">Meaning</th>
  </tr></thead>
<tbody>
  <tr>
    <td class="tg-0pky">🛑</td>
    <td class="tg-0pky">An exception here will trigger a System Crash or affect System integrity</td>
  </tr>
  <tr>
    <td class="tg-0pky">⚠️</td>
    <td class="tg-0pky">An exception here will show the user a red warning message</td>
  </tr>
  <tr>
    <td class="tg-0pky">ℹ️</td>
    <td class="tg-0pky">An exception here will show the user a yellow caution message</td>
  </tr>
</tbody>
</table>

***
## Table of Contents
* About archOS
* Booting and First Startup
* Login Screen and User Accounts
* Main Menu
* Status Bar
* Pre-installed Programs
* External Programs
* System Preferences and Update
* Troubleshooting
***

## About archOS
archOS is a fictional Console-Based Operating System simulator. It can run both on 64 and 32-bit Windows systems. It is optimized to run on Windows XP and later, as its behaviour on older systems is unknown.<br><br>
The concept of archOS was born in 2021 and its first release was made in Python.<br>
Over the years, many other releases were produced, in various programming languages, but none even came near to the level of complexity of this one.<br>
This is just a little project of mine, created to expand my knowledge about coding and computers in general.
***
## Booting and First Startup
### Booting
To ensure the correct execution of the System, and to enhance user experience, archOS should be launched from a *full-screen CMD window*, with a minimum size of 100x30 (🛑). This will grant the System the best possible running environment.<br><br>
Once the System is launched and booting, the user will be shown the archOS logo for 2 seconds, followed by the text _"Booting up..."_ shown in yellow underneath. 
![archOS Bootup Logo](https://i.imgur.com/f42Uake.png)
> _Bootup Logo_

After this short period has passed, the System checks for the presence of _"firststart.txt"_ in the main folder, and continues accordingly (either by launching the Login Page or the First Start Setup).
### First Startup
If the System detects the presence of _"firststart.txt"_ in the main folder, thus indicating a fresh install of the System, the user will be shown the _Setup Screen_, which will ask for Username and Password (optional(ℹ️)) for the main user of the PC.
> _It is strongly recommended to set a Password for any User Account with Administrator privileges (such as the main user), as they can edit core System Files and Preferences._

![First Start Setup](https://imgur.com/2B9ZhoO.png)
> _First Start Setup_

Once the User Account Setup is done, the user will be prompted to enter some parameters for other System Preferences (such as the Screensaver Timer). Remember that all the values can be later modified in the System's Preferences menu.

## Login Screen and User Accounts
### Login Screen
The Login Screen consists of a simple User Interface. Once the System has loaded the User Accounts data file (🛑), the user will be asked for a Username and (eventually(ℹ️)) the corresponding Password.<br>
Access will be granted only by entering the right combination, otherwise, an error message will appear(⚠️).<br>
![The Login Screen](https://imgur.com/uj7bt3c.png)
> The Login Screen
### User Accounts
User accounts are a container for personalized parameters of the System, such as Preferences or exclusive file access (future updates).<br>
The main structure of User Account data is as follows: **Username**, **Password**, **Administrator Status**.<br>
The **Username** parameter is not only needed for the Login Screen but also for the correct displaying of information and personalization preferences.<br>The **Password** parameter is necessary to grant the first and immediate layer of security to the User Account. If during the User Account creation process, no Password was set (ℹ️), the parameter will be set to `NULL`.<br>The **Administrator Status** parameter is instead used to limit (or grant) access to certain critical System settings and files (Such as the System Updater and Preferences that apply for all User Accounts). If a non-administrator user tries to access, for example, a restricted menu, an error message will be displayed (⚠️).<br>
![Not Allowed Error](https://imgur.com/T73QEUT.png)
> User Not Allowed Error Message
# 🚧 NOT YET FINISHED. WORK IN PROGRESS 🏗️

***
<sub>BoredApe, 2024</sub>


