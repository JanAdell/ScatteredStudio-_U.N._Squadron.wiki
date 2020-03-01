## Screen Analysis

In the beginning we can see an introductory screen, branding the game's logo, as well as the copyright of the product.

<p align="center">
  <img width="500" height="250" src="https://github.com/JanAdell/ScatteredStudio-_U.N._Squadron/blob/master/Wiki%20Contents/UI/start.jpg?raw=true">
</p>

Before jumping into the game, the player can edit different settings in the Options section, containing gameplay settings, audio settings and game pad settings.

<p align="center">
  <img width="500" height="300" src="https://github.com/JanAdell/ScatteredStudio-_U.N._Squadron/blob/master/Wiki%20Contents/UI/mode.png">
</p>

After pressing the Start option, the player will be given the option to choose which pilot they want to play as.

<p align="center">
  <img width="500" height="250" src="https://github.com/JanAdell/ScatteredStudio-_U.N._Squadron/blob/master/Wiki%20Contents/UI/pilot.png?raw=true">
</p>
After choosing the pilot the player is going to use, the game moves onto a screen where Commander Shiki Vashtals debriefs the upcoming mission. This happens each time the player begins a new mission.
<p align="center">
  <img width="500" height="250" src="https://github.com/JanAdell/ScatteredStudio-_U.N._Squadron/blob/master/Wiki%20Contents/UI/mission.png?raw=true">
</p>

Then the player is given the option to shop. This option appears between missions, just as the debriefing.

<p align="center">
  <img width="500" height="250" src="https://github.com/JanAdell/ScatteredStudio-_U.N._Squadron/blob/master/Wiki%20Contents/UI/air.png?raw=true">
</p>

<p align="center">
  <img width="500" height="250" src="https://github.com/JanAdell/ScatteredStudio-_U.N._Squadron/blob/master/Wiki%20Contents/UI/bullets.png?raw=true">
</p>

Then the player is brought into the game screen, where he controls a plane and fihts back waves of enemies as he progresses through a level.

<p align="center">
  <img width="500" height="300" src="https://github.com/JanAdell/ScatteredStudio-_U.N._Squadron/blob/master/Wiki%20Contents/UI/in%20game.jpg?raw=true">
</p>

As can be seen above, the player is shown various kinds of information.

- Red: We can see information about the player, such as score, money they posses, current level and current POW. A portrait of the chosen pilot can also be seen, which reacts to hits and changes depending on the situation.

- Blue: The player is displayed both the energy bar and ammo remaining for thier special weapons. The energy bar (bottom left) represents the player's health gauge. When receiving damage said gauge will decrease, making the player loose a life if it reaches 0. The ammo can be seen on the bottom right, and is represented by a numerical value telling the player how many shots of a certain weapon are remaining.

If the player clears a mission successfully, values and text describing the player's progress will appear before going back to the defriefing section.

<p align="center">
  <img width="512" height="256" src="https://raw.githubusercontent.com/JanAdell/ScatteredStudio-_U.N._Squadron/master/Wiki%20Contents/UI/stage%20clear.jpg">
</p>

If all lives are lost, an GAME OVER screen will appear, asking the player if they want to continue or allowing them to quit to main title.

<p align="center">
  <img width="500" height="300" src="https://github.com/JanAdell/ScatteredStudio-_U.N._Squadron/blob/master/Wiki%20Contents/UI/game%20over.jpg?raw=true">
</p>

Otherwise, if the player completes the game, a small cinematic were the pilots celebrate victory appears.

<p align="center">
  <img width="256" height="224" src="https://raw.githubusercontent.com/JanAdell/ScatteredStudio-_U.N._Squadron/master/Wiki%20Contents/UI/unsquadron30.gif">
</p>

### Workflow Diagram

<p align="center">
  <img width="1280" height="720" src="https://github.com/JanAdell/ScatteredStudio-_U.N._Squadron/blob/master/Wiki%20Contents/UI/Flow%20Diagram.JPG?raw=true">
</p>

As we can see in the workflow diagram, the main loop is contained between the mission or level screens, debriefing screens and shop screens, which continues until the player has either lost or completed the game.  