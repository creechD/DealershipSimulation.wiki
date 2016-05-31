Welcome to the DealershipSimulation wiki!

This wiki will serve as documentation for most of what is created in this project.  The first part of this wiki will give a high level overview of the major programs used, then it will discuss the program governing the logic of all agents in the simulation.  Pages will be created for each major class describing features that are currently implemented and design goals for what still needs to be added.  A master TODO list will also be created for our reference.

# dealershipSim.py
This is the program that runs the simulation.  It defines all of the variables used by pygame to generate the window and most things in the window (text boxes and buttons).  the primary function, MainLoop, serves as the game's looping engine.  dlr.clock.tick(20) prevents the program from going faster than 20 frames per second.  Within the loop, self.paused determines whether or not actions in the simulations are taken by the agents.  The call to dlr.dealershipActions() tells the game to execute all actions in the dealership. 
Each agent has a timer built in to determine whether or not it can preform an action.  Currently, both customers and salespeople move once every 2 seconds (built into their class), and the dealership can only spawn a new customer once ever 2 seconds too.

#  