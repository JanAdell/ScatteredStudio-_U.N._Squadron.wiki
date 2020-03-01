<p align="center">
  <img width="600" height="89" src="https://raw.githubusercontent.com/JanAdell/ScatteredStudio-_U.N._Squadron/master/Wiki%20Contents/Design/UNSquadronLogo.png">
</p>

## Narrative Structure

U.N. Squadron has little narrative  in it. We have a premise, which is fighting against an arms dealers group named Project 4, but its not elaborated on. Since the game is based on a pre-existing piece of narrative, the game only takes its aesthetic and characters to create an unrelated experience.

## Basics

Since the game is a side scroller shoot 'em up, the player will be restricted to mainly 2 actions, moving and shooting. As we'll explain later, these two actions can be either restricted or enhanced depending on character selection, plane and weapon selection.

When the player is hit with a projectille or collides against an enemy or vertical wall, they enter a state in which the plane is on fire and flying becomes hindered. At the same time, the energy bar decreases (basically working as an hp bar).

<p align="center">
  <img width="640" height="480" src="https://raw.githubusercontent.com/JanAdell/ScatteredStudio-_U.N._Squadron/master/Wiki%20Contents/Design/un-squadron-03.png">
</p>

## Controls

The player can move in 8 degrees of movement with the D-pad or joystick. For attack related imputs there are only 3, shooting the base weapon, using the special weapon, or switching between special weapons (in case of having more than 1).

## Playable Characters

While in the arcade version each playable carachter was differentiated by which plane they piloted, with the addition of progression and plane shop options in the SNES version, they were given different passives in order to still differentiate them and they were made to begin with the same plane.

<p align="center">
  <img width="500" height="443" src="https://raw.githubusercontent.com/JanAdell/ScatteredStudio-_U.N._Squadron/master/Wiki%20Contents/Design/tumblr_mx0f6hejPS1t0ow0mo1_r1_500.gif">
</p>


### Shin Kazama

The main character of the manga series, in game he upgrades his weapons at a faster rate than the other pilots. 

![](https://raw.githubusercontent.com/JanAdell/ScatteredStudio-_U.N._Squadron/master/Wiki%20Contents/Design/1049060-shin.jpg)

### Mickey Simon

Mickey can use more than one special weapon at a time. It is also noteworthy that special ammo caches will grant him double the refilled ammo.

![](https://raw.githubusercontent.com/JanAdell/ScatteredStudio-_U.N._Squadron/master/Wiki%20Contents/Design/1049061-mickey.jpg)

### Greg Gates

The sturdiest of the three units, being able to take more hits than the other two and having no downtime when hit.

![](https://raw.githubusercontent.com/JanAdell/ScatteredStudio-_U.N._Squadron/master/Wiki%20Contents/Design/1049062-greg.jpg)

## Other Characters

In the game we can find two more characters which are tasking with assisting the player in each mission.

* **Commander Saki Vashtal**: Commanding officer at U.N. Squadron. Briefs the player on their mission and informs them of the payout destined to destroying the main target.

* **McCoy**: Shopkeeper who sells weapons and planes to the player.

<p align="center">
  <img width="522" height="340" src="https://raw.githubusercontent.com/JanAdell/ScatteredStudio-_U.N._Squadron/master/Wiki%20Contents/UI/mission.png">
</p>

## Progression 

In U.N. Squadron we find a progression system which borrows elements from RPG games. This progression system is based on allowing the player to make a first character choice (each having strong and weak points), leveling them up as you play, and then purchasing planes and leveling them up as well to enhance their weapons.

New planes and weapons are purchased through currency between stages in order to allow the player the possibility to enhance their arsenal. 

## Weapons

* **Cluster Bomb**: Upon activation a ring of explosions emanates from the ship outwards hitting a delimited range from the position it was casted.

* **Phoenix**: 3 missiles which seek enemies when fired.

* **Falcon**: A missile which drops to the lowest part of the screen and starts moving forward until colliding with something.

* **Bullpup**: Upon activation five missiles are propelled forward and then fan outward.

* **Supershell**: A heavy calibre laser which fires forward and allows to hit multiple enemies at once.

* **Thunder Laser**: 3 beams are shot from the plane, one movin forwards, and the other two diagonally upward and downward respectively.

* **Bomb**: An explosive which is released downward.

* **Napalm**: A projectile which, upon reaching the floor, causes flames to spread both forward and backward from point of impact.

* **Gunpod**: A gun which allows the player, upon activation, to shoot diagonally forward.

* **Sailing Missile**: 3 missiles which are propelled upwards.

* **Mega Crush**: Destroys everything on screen.

<p align="center">
  <img width="500" height="443" src="https://raw.githubusercontent.com/JanAdell/ScatteredStudio-_U.N._Squadron/master/Wiki%20Contents/Design/46693-u-n-squadron-snes-screenshot-choose-which-extra-weapons-you.gif">
</p>

## Items

* **POW**: Item needed to level up the plane the player is using and, in turn, its main weapon. Orange POWs have a value of 1, while blue ones have a value of 3. POWs are dropped by orange enemies when destroyed.

Below are the charts defining player level depending on POW amount:

**Shin Kazama**

| Level | POW |
| ---------- | ---------- |
| 2 | 2 |
| 3 | 9 |
| 4 | 18 |
| 5 | 32 |
| 6 | 56 |
| 7 | 80 |


**Mickey Simon**

| Level | POW |
| ---------- | ---------- |
| 2 | 3 |
| 3 | 12 |
| 4 | 22 |
| 5 | 37 |

**Greg Gates**

| Level | POW |
| ---------- | ---------- |
| 2 | 4 |
| 3 | 15 |
| 4 | 26 |
| 5 | 42 |

* **Smart Bomb**: Damages all enemies on screen (will destroy enemies which only require 1 hit to destroy).

* **Energy capsule**: Restores energy to the plain upon pick up.

* **Bonus Star**: White star which grants $50.000 upon collection.

* **Weapon Reload**: Refills weapon ammunition.

* **Windmill**: Grants full plane repair on pick up.

* **Unicorn**: The mascot of U.N. Squadron. Generates an electric field which surrounds the plane allowing the player to take 3 extra hits.

## Planes

Planes are the way for the player to be able to use different purchasable special weapons. Each plane allows different special weapon choices to buy from the shop, when unlocked.

All the plains have a level, which relates to their default weapon, the vulcan cannon (normal fire). Some planes can level up to higher values than others.

* **F-8E Crusader**: Starter aircraft for every playable character. Can carry basic equipment, and level up to a maximum of 5.

* **F-20 Tigershark ($250,000)**: Plane optimized to be an all-rounder against both aerial and terrestrial enemies. Can reach a maximum level of 5.

* **F-14D Tomcat ($300,000)**: Plane optimized for forward attacks. Can reach a maximum level of 5.

* **A-10 Thunderbolt II ($350,000)**: Plane optimized to fight against terrestrial enemies, adapted to equip the largest amount of ground weapons. Can reach a maximum level of 3.

* **YF-23 Stealth Ray ($500,000)**: Plane optimized for aerial combat, adapted to equip upward firing weapons. Can reach a maximum level of 6.

* **F-200 Efreet ($1,000,000)**: Plane built to carry every special weapon in large quantities. Can reach a maximum level of 7.

<p align="center">
  <img width="700" height="613" src="https://raw.githubusercontent.com/JanAdell/ScatteredStudio-_U.N._Squadron/master/Wiki%20Contents/Design/us6.png">
</p>

## Puntuation and Currency 

The player gains points as he destroys enemies. Enemies can have different point values, but the change from points to money is always the same, 100 points equals 300$.

There are also ways in which the player can earn money directly. In missions with bonus stars the player gets 50.000$ for each life lost if the mission is completed. There are also supply truck missions which award the player with 20.000$.

## Types of enemies 

We can mainly find two types of enemies in U.N. Squadron, air units and ground units.

Air units are the principal enemy throughout the game, since they appear in every level. Ground units are present in a lot of levels as well, but since some levels take place in the sky or not in a place with solid ground, they're not found in every mission.

We can classify all enemies, ariborne or ground based, into two groups. One hittable enemies and non-one hittable enemies. 

One hittable enemies reward 100 or 200 points. One hittable enemies which reward 200 points usually have harder patterns to avoid or tracking attacks, while 100 point ones have more linear movement or predictable and slow attacks.

A part from bosses we can find multiple enemies which wistand multiple hits from our vulcan weapon. These usually act as focus point during certain level sections and reward 400 points upon destruction.

## Levels and Bosses

# MISSION 1. Frontline Base 

A straightforward level with both air and ground enemy units, and some vertical walls the player has to avoid. The vertical walls usually hold anti-air artillery units which the player has to either avoid at all costs or prioritize destroying.
 
### **ENEMIES**

|Name | Money | 
| ---------- | ---------- |
|Green Helicopters  | $300 |  
|Orange Helicopter |$300  |   
|Green Turret |$500 |   
| Orange Turret| $500|   
| Big Turret |$800 | 
|Tank|$300 | 

### **BOSS**
|Name | Description |
| ---------- | ---------- |
|Missile Tank| A simple boss with almost no movement. Has 2 attacks consisting of a linear barrage of missiles and guided missiles. The glowing beacon can be shot to destroy the guided missiles as they are going to be fired. | 


# MISSION 2. Thunderstorm  

A completely aerial level, with enemy planes flying in formation from one end to the other of the screen as well as tougher enemies in the form of jets which shoot hooks at the player.

### **ENEMIES**

|Name | Money | 
| ---------- | ---------- |
|Propelled hooks  | $0 |  
|Medium camouflage jet |$300  |   
|Blue Jet |$300 |   
| Big Orange jett| $600|   
| Big camouflage jet |$600 | 
|Green Fighter Plane|$1200 |

### **BOSS**

|Name | Description |
| ---------- | ---------- |
|Stealth Bomber| This boss has 2 main weapons, a rear firing cannon and mines which scatter into 8 shots (which are fired in pairs).  | 

# MISSION 3. Forest 

This level places the player in the center of a populated forest, having him deal with both air and ground units, as well as enemies hidden within the foliage. A new enemy unit is introduced in this level which floats near the player.

### **ENEMIES**

|Name | Money | 
| ---------- | ---------- |
|Small camouflage jet  | $300 |  
|Big camouflage jet |$300  |   
|Blue Jet |$300 |   
| Gray Jet| $300|   
| Brown Plane |$300 | 
|Grey Missile Tank|$300 |
|Small Orange Jet|$300 |
|Orange Missile Tank|$300 |
|Grey Missile Turret|$300 |
|Orange Missile Turret|$300 |
|FlameThrower|$800 |

### **BOSS**

|Name | Description |
| ---------- | ---------- |
|Forest Fortress| A slow attacking boss which has canons and missile launchers. The missile launchers act as weak spots when open.  | 


# MISSION 4. Desert  

This level makes the player traverse a desert and some caves as he fends off the enemy. It boasts a high number of ground units.

### **ENEMIES**

|Name | Money | 
| ---------- | ---------- |
|Green Helicopters  | $300 |  
|Orange Helicopter |$300  |   
|Truck |$300 |   
| Medium camouflage jet| $300|   
| Blue Jet |$300 | 
|Grey Missile Turret|$300 |
|Orange Missile Turret|$300 |
|Big camouflage jet|$600 |
|Grey Tank|$600 |
|Battle Chopper|$1200 |

### **BOSS**

|Name | Description |
| ---------- | ---------- |
|Ground Carrie| This boss can release smaller enemy planes, shoot artillery vertically, as well as shoot missiles and canonballs to the player. The vertical artillery and the plane release bays can be disabled by attacking them in the precise instance (when about to fire or when flashing yellow respectively).  | 


# MISSION 5. Clouds 

Another aerial based level, where the player is forced to dodge heavily due to the enemy planes patterns.

### **ENEMIES**

|Name | Money | 
| ---------- | ---------- |
|Gray Jet  | $300 |  
|Small camouflage jet |$300  |   


### **BOSS**

|Name | Description |
| ---------- | ---------- |
|Stealth Fighters| The boss consists of three Stealth Bombers of smaller size which can shoot missiles forward and spread shots backwards.  | 

# MISSION 6. Ocean 1 

This level is based on air to water combat, making the player fight off a submarine which barrages him with attacks. While the fight unfolds an enemy unit will fly around trying to harm the player.

### **ENEMIES**

|Name | Money | 
| ---------- | ---------- |
|Brown Jet  | $300 |  

### **BOSS**

|Name | Description |
| ---------- | ---------- |
|Nuclear Submarine 'Seavet'| This boss uses two different attacks, a big missile which causes an AOE explosion and a vertical artillery barrage which explodes into mines which then descend slowly.  | 

# MISSION 7. Ocean 2 

A level where the player has to fight against a whole fleet of air and ground enemies above an aircraft.

### **ENEMIES**

|Name | Money | 
| ---------- | ---------- |
|Green Helicopters  | $300 |  
|Orange Helicopter |$300  |   
|Boats |$300 |   
| Small camouflage jet| $300|   
| Blue Jet |$300 | 
|Stealth Fighters|$300 |
|Big camouflage jet|$600 |
|Big Orange jet|$600 |

### **BOSS**

|Name | Description |
| ---------- | ---------- |
|Battleship 'Minks'| This boss fight is based on the player facing a much bigger enemy which has multiple weapons. The player has to destroy all the elements (weapons, communication towers, etc) on the ship to win the fight.|

### Canyon 

This level takes place inside a canyon and presents new elements, like the automated guns inside rocks or napalm dropping planes.

* **SR-71 Blackbird**: This boss has two attacks, a barrage of seeking missiles and a bigger single fire missile which is not seeking.

### Cave

In this level the player will be placed in a cavern where an overwhelming amount of enemies will be attacking him simultaneously from every angle.

* Ceiling Machine: This boss attacks the player with his pair of flamethrowers, as well as the support of smaller flamethrowers and cannons mounted on conveyor belts. It has a blue orb as weakspot. Since this boss hangs from the ceiling it might be hard to deal with forward facing weapons.

### Project 4 Base 

This level pins the player against all the threats he's faced before, as well as a Sub-boss before the final fight inside Project 4's base.

* **Sub-Boss, VTOL Aircraft**: This boss hoasts a wide range of weapons, being able to fire diagonaly downwards, as well as fire missiles both upwards and downwards (the latter following the ground once they reach the lowest point).

* **Project 4 Ship**: This is the final boss of the game. The fight is based on the player stripping the enemy plane of its defenses (destroying its weapons and hull), until a blue orb is exposed. The blue orb works as weak spot, which the player needs to focus on.

