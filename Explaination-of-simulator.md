To create the simulator, four different queues were created for each processor. The processes were loaded into the processors based on the criteria of the scenarios and the scheduling method selected. The processes and processors were created using objects. The processor objects have the attributes of speed and memory. The process objects have the attributes: service time, arrival time, memory, total time, the priority of the process for the ML algorithm, the rank of the process based on the SJF sorting algorithm, the remaining time a process has (rt) for when it has been kicked off a processor, start time, end time, and a boolean(done) which flags whether the process has finished or not. 

To select which scenario to run and which scheduling algorithms to use, two variables took in which algorithm and which scenario was selected by the user. The program then had a switch statement that sent the user to the chosen scenario, and within each case of the switch, another switch with each of the five scheduling algorithms ran the selected sorting algorithm for the scenario. To calculate the total system turnaround time the number of total cycles on each processor after all the processes had been loaded was calculated and the processor with the most cycles from all the run processes was used to determine how long the system had run.   

 


## FIFO:

For the first scenario, the processes were loaded into the processor queue based on which processor had the least amount of cycles in it so far. To calculate the total amount of cycles, the processor that had the highest total number of cycles was selected. 

For the second scenario, the processes were loaded into the processor queue based primarily on whether the process fit into the memory space of the processor. However, the number of cycles already on the processor was not considered. 

For the third scenario, the processes were loaded into the processor queue based on processor speed. This was determined by dividing the total number of cycles that the processor had in it already by the processor speed, to ensure that the processes were evenly distributed between the processors of different speeds. More processes were places on the processors with fasted cycles per second speeds, because they would be processes faster.

For the fourth scenario, the processes were loaded into the processor queue based on their arrival times. This was done by creating a priority queue of arrival times and iterating through the priority queue and distributing the processes into the four processors. This ensures that the processes were put onto the processors in a correct order for their arrival times.

## SJF:

For the first scenario, the processes were added to a priority queue based on which had a shorter service time. The service times were then popped from the priority queue one at a time, the process that the service time belonged to was found, and the process was added to the processor with the least amount of cycles run on it. To calculate the total number of cycles, the processor with the highest total cycles upon completion was found.

For the second scenario, the processes were added to a priority queue based on which had a shorter service time.  The service times were then popped from the priority queue one at a time, the process that the service time belonged to was found, and the process was added to the processor with the least amount of cycles run on it, that had the required amount of memory needed to run the process.

For the third scenario, the processes were added to a priority queue based on which has a shorter service time. The service times were then popped from the priority queue one at a time, the process that the service time belonged to was found, and the process was added to the processor with the least amount of cycles run on it. To find the processor with the least amount of cycles run on it, the total number of cycles that had been run on the process was divided by the speed of the processor. Therefore the processes were evenly divided between the processers based on their speed. 

For the fourth scenario, two priority queues were created. One sorted the arrival times of the processes from earliest to latest, and the other stores the service times of the processes from shortest to longest. The priority queue of service times was then turned into an array, where each process was assigned an SJF ranking based on their service time. Once each of the four processors had a process loaded onto it, the next arrival time was popped from the queue. If the arrival time was less than the number of cycles on the processor with the fewest amount of cycles on it, then all of the processes were searched through for any other processes that had an arrival time before the current time, was not marked as done, and had a ranking lower than the current process. If an already arrived process with a higher ranking was found, this process was added onto the  processor with the fewest cycles and the current processes was added back to the priority queue. Before each process is added to a processor, it is checked that it is not done.  


## SRT:

*for the SRT sorting algorithm, the process is the same as the SJF sorting algorithm until arrival times become a factor*

## RR:


## ML: