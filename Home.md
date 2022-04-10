Welcome to the OS_Project1 wiki!
By Eshen Brinkert

This simulator allows the user to use one of five different processing methods to run a series of fifty processes. These processes are loaded onto four processors in four different possible scenarios.
 
These processes arrive at random times and have random service times. The randomness of the processes is accomplished with a mersenne twister random number generator, and by seeding the same number each time it can be assured that the fifty processes are the same throughout each scenario run. 

The five processing methods include FIFO, SJF, SRT, RR, and ML. More information about these methods can be found [here](https://github.com/enkb123/OS_Project1/wiki/Explaination-of-scheduling-methodology).

The simulator takes into account the runtime of the processes, and their memory and places them into the processors accordingly, based on the memory and speeds of the processors. For more information about the simulator go [here](https://github.com/enkb123/OS_Project1/wiki/Explaination-of-simulator).

The results will reveal how speed and memory variations of the four processors affect how the processes are distributed and how many context switches occur based on these changes. They will also compare how the different scheduling methods affect the distribution. To view and understand the results go [here](https://github.com/enkb123/OS_Project1/wiki/Results).

