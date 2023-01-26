Welcome to the Group-project wiki!

// 

/* @author William Mather and Joshua Mather

// 

Text adventure game with 2 fights using the DND combat system utilising random values on a scale of 1-20 with fixed bonuses to give advantages during combat.

6 features:

 -A simulated dice roll to imitate a 20 sided die and smaller dice as well

 -2 seperate distinct combat encounters featuring different number and difficulties of enemies

 -An 'Armour class' system where the player or opponent must meet or beat a specified armour value before being able to deal damage

 -Health, attack bonus, and damage stats all affected by an array of other stats

 -A downtime section between combats where a player can explore a small area to find the next encounter

 -different actions on a players turn, such as melee attack, spells, dodging

Joshua Worked on the main menu
William created functions for the different dice
We both worked on the encounters
                    
                                                             Project

Main menu
![image](https://user-images.githubusercontent.com/114746562/212551090-33fc299a-ac6d-432a-ab0f-064717a785cf.png)

![image](https://user-images.githubusercontent.com/114746562/212551109-1e19322b-5928-47b3-a29b-a080cb39ca5f.png)

![image](https://user-images.githubusercontent.com/114746562/212664295-37d12852-0fc8-43ff-b52e-f4d35932989e.png)


Goblin Encounter
![image](https://user-images.githubusercontent.com/114746562/212664226-25a0befd-8e7a-44f4-b574-41aea5e1e52c.png)

Added linkto dice rolling function in Game class
![image](https://user-images.githubusercontent.com/114746562/212934729-de7d5b9e-6786-4fe7-a944-58058e361b64.png)

Problems running the program:
For some reaosn we are unable to run the program Will thinks we can figure it out but I'm not sure. 
![image](https://user-images.githubusercontent.com/114746562/212942042-a02c5c84-da0f-4ff3-8a42-cb21c7182365.png)

Derek helped us fix the issue. it turned out we were not calling the Class properly.

Out code starts but ends strraight away instead of continoue with the rest of the game:
![image](https://user-images.githubusercontent.com/114746562/214862048-bae29816-7148-453f-af00-94c4ef3001f4.png)


fixed this issue and added the ability to see what you roll:
![image](https://user-images.githubusercontent.com/114746562/214870819-1b566f8b-7ff2-42a0-bffe-357356576738.png)

Was able to allow players to build their character

Accidently caused a stack overflow
![image](https://user-images.githubusercontent.com/114746691/214879089-e6832240-4ff7-4d07-b89c-8d9be5d2b826.png)
Teehee

after fixing the overflow can no longer avoid this situation
![image](https://user-images.githubusercontent.com/114746691/214879943-71c2b32b-5ee6-42fb-bbb8-34f71c593cf6.png)

The maths for the player damage display is wrong:
![image](https://user-images.githubusercontent.com/114746562/214909072-f8aeb1aa-f32e-458f-9bd4-051ed808ca9d.png)

