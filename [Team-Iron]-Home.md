# Submission Notes

_NOTE: `*` Denotes entries relevant to our feature individually, not as a part of the application as a whole_ \
_NOTE: `[#]` See Suffix #_

### Source Code

Project located on [GitHub](https://github.com/lfaivre/Psyche-Cobalt-Mobile-App-Updated)<sup>[[1](https://github.com/lfaivre/Psyche-Cobalt-Mobile-App-Updated/wiki/Home/#suffix)]</sup>

### Build Application

_NOTE: Requires [Expo CLI](https://www.npmjs.com/package/expo-cli) ([Documentation](https://reactnative.dev/docs/getting-started))_

_NOTE: We have only been able to test builds on iOS devices, so there might be some unexpected behavior on Android devices. We fully intend to start testing on Android shortly._

For the development build, see the [README](https://github.com/lfaivre/Psyche-Cobalt-Mobile-App-Updated/blob/master/README.md).

For the native production build, see the [wiki](https://github.com/lfaivre/Psyche-Cobalt-Mobile-App-Updated/wiki/Expo-to-Ejected-(Native)).

### Introduction

Our team (Iron) decided to develop a game to integrate in to the NASA Psyche mobile application. The game is meant to be a fun and interactive way to learn facts about the mission.

### Technical Overview

#### Tech Stack

- Written purely in JavaScript
- React + React Native <sup>[[1](https://github.com/lfaivre/Psyche-Cobalt-Mobile-App-Updated/wiki/Home/#suffix)]</sup>
- [Expo](https://docs.expo.io/versions/latest/workflow/expo-cli/) (utilizing up-to-date CLI)<sup>[[1](https://github.com/lfaivre/Psyche-Cobalt-Mobile-App-Updated/wiki/Home/#suffix)]</sup>
- Firebase database integration<sup>[[2](https://github.com/lfaivre/Psyche-Cobalt-Mobile-App-Updated/wiki/Home/#suffix)]</sup><sup>*</sup>

#### External Libraries<sup>*</sup>

- [React Native Game Engine](https://www.npmjs.com/package/react-native-game-engine)
- [Matter.js](https://www.npmjs.com/package/matter-js)

#### File Structure<sup>*</sup>

````
. Psyche-Cobalt-Mobile-App-Updated/app/game
|
|--- components
|
|--- engine
|    |
|    |--- renderers
|    |
|    |--- systems
|
|--- tutorial
````

`components/`: Visual elements of the game view which include modals, navigation bars, and containers for game elements\
`engine/`: The top-level directory for data and functions related to the React Native Game Engine and Matter.js libraries\
`renderers/`: Contains the visual entity components used by React Native Game Engine and Matter.js\
`systems/`: Contains the game systems (logic) used by React Native Game Engine and Matter.js\
`tutorial/`: Contains data, navigation, and view components used for the tutorial

### Navigation to Feature<sup>*</sup>

After building the application it will open up within a simulator or physical device on the home screen. Tap the hamburger menu in the upper-left corner to open up the navigation drawer. Scroll down to the 'Games' dropdown menu, and then select 'Game One'. Switch the simulator or phone to landscape mode<sup>[[3](https://github.com/lfaivre/Psyche-Cobalt-Mobile-App-Updated/wiki/Home/#suffix)]</sup> (you might have to unlock the system orientation) and you will be at the home game screen.


### Feature Navigation<sup>*</sup>

The home game screen currently has two options: 'start' and 'view tutorial'.

start: This will start the game\
view tutorial: Click 'previous', 'next', and 'exit' to navigate the tutorial

During the game there is a single button in the top-left corner that is used to bring up the in-game navigation modal. The in-game navigation modal has two options: 'restart' and 'exit game'.

restart: This will restart the game\
exit game: This will exit the game and bring you back to the home game screen


### Game Description<sup>*</sup>

After clicking 'start' (or 'restart') you will be taken to a screen with a purple box just below middle-center. This will eventually be a Psyche rover sprite asset. In the upper-right corner there is a score and level. In the bottom-left corner there are three circular containers for power ups. Finally, in the bottom-right corner there is a health bar.

The goal of the game is to protect the Psyche rover from objects as it flies through space on its way to the Psyche asteroid.

You will see large gray objects moving towards you. These are space rocks of all kinds, tap them to remove them from the path of the rover. Tapping them will also add a varying amount to your score. If they hit the rover, you will be deducted health points. Objects that can hit the rover and damage it are called "dangers". Some dangers cause more damage than others, and may have varying speeds and densities (amount generated per unit time).

Other elements that you will see are smaller objects that have have different icons. They tend to move quicker than the space rock, and can't damage the rover. These are called power ups, and they are used to help you in the game. Currently there are three different power ups: clear screen, clock, and health.

clear screen: This is represented by an explosive icon, and will clear the screen of all dangers and add to the score\
clock: This is represented by a timer, and will slow the speed of the dangers for three seconds\
health: This is represented by tools, and will add a variable amount to the health status

Tapping power ups as they fly on screen will add them to the power up containers in the bottom-left. You can store up to three power ups in the containers at a time. Tapping the power ups in the containers will immediately perform their effect.

You progress through the game by your score. Simply protecting the rover will not progress you through the game quickly, so aim to remove as many dangers from the screen as possible. As you progress through the levels, the speed and density of the dangers will increase and will make the game increasingly complex.

The idea here is to model the level progression based on actual rover checkpoints as it makes its mission to the Psyche asteroid. So think as you progress through the levels, you aim for a successful mission which is a victory in the game. You will be able to play past the victory level, and this is for a potential feature to be added later<sup>[[2](https://github.com/lfaivre/Psyche-Cobalt-Mobile-App-Updated/wiki/Home/#suffix)]</sup>.

### Technical Description<sup>*</sup>

This section is in-progress. To get a better understanding of the code please see the resources located in the [wiki](https://github.com/lfaivre/Psyche-Cobalt-Mobile-App-Updated/wiki/Resources). If you have any questions in the meantime, please let us know.

NOTE: There are a [few known bugs](https://github.com/lfaivre/Psyche-Cobalt-Mobile-App-Updated/issues) with the application, if you notice any additional errors please feel free to [submit an issue](https://github.com/lfaivre/Psyche-Cobalt-Mobile-App-Updated/issues/new).

### Development Notes

As this is the beta version, the game is incomplete. Here is a list of improvements that are still left in our development plan.

* Replace temporary emojis with actual art assets from our graphic designer
* Replace background with art asset from our graphic designer
* Add more functionality and complexity to the levels, we only have a basic implementation working
* Add smoother transitions during entity addition and removal
* Complete tutorial
* Integrate facts about the Psyche mission into game screens
* Integrate relevant text about the mission into the game (i.e. level titles)
* Refactor code for performance, there is some repetition that can be extracted into helper functions
* Alter styles (fonts, colors, sizes, etc.) to meet NASA style and brand guide
* Follow technical compliance where possible

These features will be implemented if we have time:

* Sounds
* Haptic feedback
* Scoreboard<sup>[[2](https://github.com/lfaivre/Psyche-Cobalt-Mobile-App-Updated/wiki/Home/#suffix)]</sup>


### Suffix

[1] The team had difficulty in the beginning trying to run the scaffolding code originally provided to us. Because the code and package versions were fairly outdated and the application wasn't too complex, we decided it would save us development time and effort to migrate to the most recent tooling. The decision has made development very simple, and has allowed for quicker output. Our thought process was that we could work with Raj and the other team(s) to fully migrate to our newer version in order to take advantage of this better tooling. If this isn't possible, please let us know. We gave ourself a few weeks in our plan to either help with the migration, or downgrade our app so that it could work with the original scaffolding. Original located on [GitHub](https://github.com/maddymz/Psyche-Cobalt-Mobile-App).

[2] One cool feature we might add is the ability to save your score to a global scoreboard. Players can see their score on the board, and aim for the top. This would be a fairly complex Firebase setup, so this will only be implemented if there is time.

[3] In order to support landscape mode fully we will have to modify the native iOS and Android builds. We are planning to hold off on this step, and a few others, until we submit for the final review and/or build the application for production.