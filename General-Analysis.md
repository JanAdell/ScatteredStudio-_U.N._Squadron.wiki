
## Genre and Characteristics

U.N. Squadron is a horizontal side scroller, which, as the name implies, places the player in an auto-scroll horizontal level (which in this case moves from left to right), where he is given control of a fighter jet and is made to fight a constant stream of enemies with different carachteristics. At the end of each level the player faces a boss.

Implied in the fact that constant enemies swarm the player, the game could also be qualified as a bullet hell, considering the proficiency needed to evade enemies and the projectiles they fire and, at the same time, fire themselves and prioritize certain targets. The game facilitates this factor in some instances by providing the player with different boosts and weapons, as well as allowing them to purchase upgrades and new ships (adding some RPG progression elements to the mix).

<p align="center">
  <img width="500" height="443" src="https://github.com/JanAdell/ScatteredStudio-_U.N._Squadron/blob/master/Wiki%20Contents/Design/source.gif">
</p>

## Similar Games

### X-Multiply

X-Multiply is an horizontal side-scroller shooter developed and published by Irem in 1989. The game took on a sci-fi thematic, depicting an alien invasion on a colony planet. However, said aliens are microscopic and attack, infect and kill the colonists, so cientists deploy de X-002 microscopic fighter (which the player plays as) into the body of a colonist infected by the alien queen.

X-Multiply was heavily compared to R-Type (game which we'll talk about later) but had an important containment point by itself. The main power up/power given to the player takes the form of two tentacles attached to the X-002, which the player can position carefully by moving the ship.

![](https://raw.githubusercontent.com/JanAdell/ScatteredStudio-_U.N._Squadron/master/Wiki%20Contents/General%20Analysis/arcade-archives-x-multiply-screenshot-10-ps4-us-09aug2019.jpg)

### R-Type

R-Type and X-multiply were the two big proposals for side-scrolling shooters by Irem in the 80's, both boasting good popularity, arguably R-Type being the most popular of the both, even though it was an older game (released in 1987, one year before X-multiply).

In R-Type, the player is tasked with controlling the R-9A Arrowhead, a spaceship, in order to fend off the alien threat known as Bydo.

While we could claim that X-Multiply was the most innovative of the two, due to the mechanic involving it's tentacles, R-Type was probably the source of that idea, since ingame the player can gain access to the Force, a circular device which works as a shield and weapon simultaneously, and which the player can reposition at will.

<p align="center">
  <img width="500" height="443" src="https://raw.githubusercontent.com/JanAdell/ScatteredStudio-_U.N._Squadron/master/Wiki%20Contents/General%20Analysis/ARC_R-Type.png">
</p>


Both R-Type and X-Multiply were critically acclaimed games, but were also regarded as some of the harder titles the genre had seen. R-Type, being more popular, still holds onto some of that reputation today.


## Market Positioning

U.N. Squadron takes a more modest approach to the genre than X-Multiply or R-Type, staying in a grounded basis. That however, doesn't mean it isn't as ambicious -as a product- as the ones mentioned before, simply approaching from a safer angle, which can mean less appeal to hardcore players, but at the same time more accessibility. 

U.N. Squadron used mainly two factors to diferentiate itself in the market. First was the shop and progression system, which were rather uncommon for scrolling shooters (you could find some where choice of character was given but customization was usually not an option) and second was the media behind it, both the manga and OVA which had come to fruition during the decade of the 80's, had given the title a good following -and not only in Japan- since U.N. Squadron was one of the first manga titles to be translated to english and exported to the US.

With all that in mind, the game positioned itself as an elongation of the manga and OVA, as well as a classic side-scrolling shooter with RPG elements, which gave it it's uniqueness.

## Technical Profile

### CPS Arcade

Even though we are analysing mainly the SNES, U.N. Squadron had it's first steps in aracde machines, making them an important element to keep in mind as well.

The game was released for the CP System (CPS in short), which was developed by Capcom. The CPS was Capcom's attempt at moving away from unique game arcade system boards to multiple game ones, making the CP System able to hold multiple games in the form of ROM cartridges.

![](https://raw.githubusercontent.com/JanAdell/ScatteredStudio-_U.N._Squadron/master/Wiki%20Contents/General%20Analysis/d7aac34b7b2479267384ee84d0b7866e.jpg)

### Super Nintendo Entertainment System

Since we'll be replicating part of the SNES U.N. Squadron version, we've delved deeper into it's technical profile, in comparison to the CPS.

![](https://raw.githubusercontent.com/JanAdell/ScatteredStudio-_U.N._Squadron/master/Wiki%20Contents/General%20Analysis/SNES.jpg)
![](https://raw.githubusercontent.com/JanAdell/ScatteredStudio-_U.N._Squadron/master/Wiki%20Contents/General%20Analysis/us1.jpg)

#### CPU 

The system has a Ricoh 5A22 CPU, which has a clock speed of 3.52 MHz, altough it is known to slow down to 2.68 MHz or 1.79 MHz when accessing slower periferials. It is a derivate of the 16-bit WDC 65C816 microprocessor.

#### Memory

The console has access to 128 KB of RAM used for general purpose, a 64KB SRAM dedicated to the video subsystem and another 64 KB SRAM dedicated to the audio one.  

#### Display

The SNES allowed various resolutions, both progressive (drawn line to line) and interlaced (drawing separated lines and then filling the rest, allowing for a perception of increased frame rate whithout extra consumption). Video in the SNES is managed by a picture processing unit (PPU) which clocks by the same signal the CPU does, generating a pixel every two or four cycles.

The system usually ran at 60 frames per second, but depending on periferials and performance of the game it could also run at 30.

In order from lowest to highest:

**Progressive:**

* 256×224 (8:7)
* 512×224 (16:7)
* 256×239 (256:239)
* 512×239 (512:239)

**Interlaced:** 

* 512×448 (8:7)
* 512×478 (256:239)

The video subsystem allowed for a total of 32768 colors, allowing 128 sprites to be shwon simultaneously, 32 per line, up to 64x64 pixels (also including smaller sizes). The system also could manage as far as 4 background images, each being able to be up to 1024x1024.

There were also various effects regarding video which were avaliable, like pixelization or color addition and subtraction.

The PPU of the SNES allowed 8 different modes, each with different layer and color codings, in order to allow programmers a wide range of freedom. 

#### Audio

The audio subsystem, called the S-SMP is a processor composed by an 8-bit CPU as well as a 16-bit Digital Signal Processor (DSP). Being designed by Sony, this subsystem is completely independent to the rest of the system.

Having a clocking speed of 24.576 MHz, the subsystems can produce stereo sounds, composed by an output coming from 8 different channels. The audio coming from said channels was generated using 16-bit audio samples and adding effects to them. 

#### Storage

Cartridges for the games allowed the user to save their in-game data in them. The games contained in these cartridges could range from 0.25 MB to 6 MB. Since so little space was needed even for the games themselves, save files for them would usually be described in megabits, making it easier to just allow storage in the cartridge itself.

At first the biggest game seen was 4 MB in storage space, but the SNES' 2 biggest titles, "Tales of Phantasia" and "Star Ocean", which were both 6MB, upped this cap.

#### Regional Lockout

This is a theme we don't usually analyze in thechnical profiles, since it is usually encapsules differences in the console's build (both in hardware and software) depending on the region or country it was sold.

![](https://raw.githubusercontent.com/JanAdell/ScatteredStudio-_U.N._Squadron/master/Wiki%20Contents/General%20Analysis/SNES_Cartridge_Comparison_bottom.jpg)
> Two SNES cartridges from the Japanese(Top) and US(Bottom) versions.

Regional lockout may occur by many reasons, but in the SNES case it is believed to be due to the closeted nature of Nintendo in the foreign market during the 80's and 90's.

## History of the Game

U.N. Squadron was released by Capcom for the CPS Arcade in 1989, and then in 1991 ported to the SNES. 

The game was designed with the intent in mind of filling a niche of giving players and potential buyers a base of already known characters to fall into when coming into the game, considering the franchises previous success in both it's manga series and OVA.



**(SE TIENE QUE HABLAR DE:**
**Genre, similar games, market positioning.**
**Technical profile: hardware used (gpu, memory), original resolution, fps, etc.**
**History of the game: Original creators, date of release, hardware, history of versions, etc)**