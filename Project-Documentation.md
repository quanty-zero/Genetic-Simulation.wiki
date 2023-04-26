### The project is designed to find a solution to the problem of survival in the created world using a genetic algorithm.

The simulation takes place on a field, consisting of square cells.

A cell of the field can be of the following kinds:

- An empty cell.
- A wall cell
- Food cell
- Poison cell
- Bot

---

Walls are used to enclose the field and to create trails within the field.

The bot is the main object of the simulation. He is able to move around the field, turn around, look at nearby cells, consume food and convert poison into food. Each bot has a health reserve, which decreases with each step the bot takes, but it can restore health by ingesting food by picking it up or stepping on it. If the bot steps on a poison cell without converting it to food, or if the bot's health drops to 0 it dies.

| ![simulation-field-example](https://i.ibb.co/SQtmrcq/image-2023-04-14-19-14-17.png) |
|-------------------------------------------------------------------------------------|
| **Example of a simulation field. Gray cells - walls. Red cells - poison. Green cells - food. Blue cells - bots.** |

---

Each bot has a direction parameter relative to the simulation field. The angle of rotation is characterized by a number from 0 to 7. The degree of rotation is equal to direction\*45.

| ![bot-direction](https://i.ibb.co/XbbsMSY/image-2023-04-14-19-27-22.png) |
|--------------------------------------------------------------------------|
| **Visualization of the bot's direction on field.** |

---

In addition, each bot has individual DNA, which determines its behavior. The bot's DNA is an array of 64 numbers from 0 to 63 closed in a circle. Each number in the array is one of the following commands:

* 0-7 - command to make a step (the bot makes a step in the direction from 0 to 7, where 0 is the upper left corner (see Visualization of the bot's direction), relative to the bot's current direction) \* \*\*
* 8-15 - grab food or convert poison to food (in the (x - 8, where x is the command) direction, where 0 is the upper left corner, relative to the bot's current direction) \* \*\*
* 16-23 - look (in the direction (x - 16, where x is the command), where 0 is the upper left corner, relative to the current direction of the bot) \*
* 24-31 - turn (turn to the angle ((24 - x) \* 45), where x is the turn command)
* 32-63 - unconditional transition. The value of the command is added to the command address pointer.

\* - The command pointer moves depending on what is in the cell that is the target of the operation. (0 - poison, 1 - wall, 2 - bot, 3 - food, 4 - nothing)

\*\* - the command is the final one. After its execution, control goes to the next bot. All other commands can be executed up to 10 times.

_By default, after executing any command the command pointer moves one position forward. If the command has the property specified under \*, the pointer moves **ADDITIONALLY** to the desired number of positions._

| ![step1](https://i.ibb.co/KFNHM2b/1.png) ![step2](https://i.ibb.co/grspXwF/2.png) ![step3](https://i.ibb.co/2s5hBP4/3.png) |
|----------------------------------------------------------------------------------------------------------------------------|
| **Where the command will direct the bot to step, depending on the current direction of the bot.** |
| **Figure 1 - bot direction 0. Figure 2 - bot direction 1. Figure 3 - bot direction 2.** |

| ![example-DNA](https://i.ibb.co/XVqbGvd/example-DNA.png) |
|----------------------------------------------------------|
| **An example of a simple bot DNA occupying 10 slots out of 64. Despite its simplicity and non-optimality this algorithm allows the bot to perform basic actions depending on the situation: ingest food, transform poison and move around the field.** |

---

#### The main rules of the simulation:

1. The simulation field is limited to the walls around it.
2. Each turn the bot loses one unit of health (a move counts as a step, grab, transform, look, turn).
3. to eat food bot must grab it or step on it.
4. If the bot steps on the poison, he dies.
5. To convert the poison to food the bot must grab it.
6. The generation is considered to have reached the task if it has lived in the simulation for more than 100,000 ticks.
7. Bot has a maximum health level. The bot's initial health level is half of this value.

---

#### The simulation process:

1. A field is created.
   1. Walls are placed on the field
2. Poison cells are placed on the field
3. The food cells are placed on the field.
4. A new bot generation is created (x, x^-2 ∈ Z)
   1. If the generation is the first, all the DNA slots are filled with random numbers
   2. If the bot generation is not the first, then the dna of the old generation is used to create a new one. Each surviving bot is copied ((x^-2)-1, where x is the number of bots in a generation) bots. A certain percentage of descendants get a mutation and the content of one of the DNA slots changes to a random value.
5. The simulation begins. Each step of the simulation:
   1. All bots take turns executing their commands
   2. Several poison cells appear on the field
   3. Several food cells appear on the field
6. Waiting until there are ((x^-2) on the field, where x is the number of bots in a generation) times.
   1. Move to step 4.2
7. If the bots have survived more than 100,000 simulation steps, then the generation has solved the survival problem. The simulation stops.

---

Therefore, using a genetic algorithm, the simulation can solve the problem of creating an algorithm for the bot to survive under given conditions. The genetic algorithm can also be applied to solve other problems, such as solving an equation with multiple unknowns, finding function extrema, finding the optimal route over graphs, and more.