//detailed explaination of simulator 
//Make sure you discuss major data storage components, pieces of functionality, and code organization. 

To create the simulator, four different queues were created for each processor. The processes were loaded into the processors based on the criteria of the scenarios and the scheduling method selected.


FIFO:

For the first scenario, the processes were loaded into the processor queue based on which processor had the least amount of cycles in it so far. To calculate the total amount of cycles, the processor that had the highest total number of cycles was selected. 

For the second scenario, the processes were loaded into the processor queue based primarily on whether the process fit into the memory space of the processor. However, the number of cycles already on the processor was not considered. 

For the third scenario, the processes were loaded into the processor queue based on processor speed. This was determined by dividing the total number of cycles that the processor had in it already by the processor speed, to ensure that the processes were evenly distributed between the processors of different speeds. More processes were places on the processors with fasted cycles per second speeds, because they would be processes faster.

For the fourth scenario, the processes were loaded into the processor queue based on their arrival times. This was done by creating a priority queue of arrival times and iterating through the priority queue and distributing the processes into the four processors. This ensures that the processes were put onto the processors in a correct order for their arrival times. 


SJF:


SRT:


RR:


MP: