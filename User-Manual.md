### The program allows you to simulate an artificial world populated by bots. The bots will get smarter with each generation until they learn how to survive in the world you have created.

---

1. To start, open the program and in the main menu select what type of world you want to create:

- World with full customization
- A random world, chosen among the preset ones (the choice is yours, of course, but nothing interesting about the world started with presets)

![1-Homepage](https://i.ibb.co/ZNtr7p9/screenshotr-2023-4-14-T21-36-40.png)

---

1\.1. If you chose to create a simulation with your own settings, you will need to set the width and height of the simulation map in the first window. The size of the map will affect the maximum possible number of objects on it. You also need to specify the number of bots in the simulation. **IMPORTANT**: the number of bots must be such that its square root is an integer. In addition to this you can specify:

- Maximum health level of the bot (the initial health level of the bot will be equal to half of this value)
- The number of health levels the bot will receive when it eats a square of food
- Number of health levels the bot will lose when poisoned by a poison cell.

_Try to find optimal parameters for fast bot evolution without breaking it._ ![2-Setup-Simulation](https://i.ibb.co/LxbLXtY/screenshotr-2023-4-14-T22-0-28.png)

---

1\.2. In the next window you can choose what percentage of bots will have their DNA mutated, and the maximum lifetime of a generation - if a generation lives longer, it will be considered to have solved the problem of survival in the given conditions. ![3-Setup-Simulation-2](https://i.ibb.co/3R6xT15/screenshotr-2023-4-14-T22-0-34.png)

---

1\.3. In the next window you can place cells on the simulation map. At the bottom of the screen you can select one of the cell types. All remaining cells will be distributed automatically. _Remember that walls always enclose the edges of the simulation map._ ![4-Simulation-Map](https://i.ibb.co/BtcSMwx/screenshotr-2023-4-14-T22-0-39.png)

---

2\. In the middle of the main screen you can see the simulation map. You can select one of the live bots and see all the information about it on the left, right down to its DNA. On the right is a list of the results of previous generations - how many simulation steps they have lived through. Below left to right there is: the sequence number of the current generation and a list of parents from which the current generation originated.

In addition to all this, on the left is the control panel of the current simulation. You can pause it to scrutinize it, and you can view the simulation statistics in the form of charts.

![5-Simulation](https://i.ibb.co/1n8n4QM/screenshotr-2023-4-14-T22-0-43.png)

---

On the graphs screen, you can select the graph you want to view. Among the possible graphs: graph of life span, graph of the number of mutations, graph of the success of individual bots.

![6-Simulation-Charts](https://i.ibb.co/5BXDVD9/screenshotr-2023-4-14-T22-0-48.png)