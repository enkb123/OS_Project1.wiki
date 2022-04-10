Read below for a detailed explaination of each type of scheduling used in this project. These scheduling methods can be selected from the menu of the code. 

## FIFO:
The FIFO scheduling method, or first-in, first-out scheduling method is one in which processes that arrive earlier have a higher priority. This method is non-preemptive and if processes arrive at the same time, they are randomly chosen to go on the processor. This is the case in this code, therefore the process selection is random. 

## SJF:
The shortest job first scheduling method is one in which processes with the lowest service time have the highest priority. This method is non-preemptive and if processes have the same service time, they will be randomly selected, otherwise the arbitration rule is chronological. The benefits of this method are that the total average wait time of processes scheduled with ths method will be the lowest it could possibly be. 

## SRT:
The shortest remaining time scheduling method is one in which processes with the least amount of remaining time for completion will have the highest priority. This method is preemtive and will "kick off" processes if another process comes in with a shorter remaining time. Processes scheduled with this method are scheduled in the order of which has the least remaining service time, or are randomly selected if the time is the same among processes.

## RR:
The round robin scheduling method is one in which processes are assigned a quantum, or a time for which they are able to run on a processor. The quantum for this code is 100000. All processes have the same priority and the method run cyclicly until all processes have finished. 

## ML:
The multilevel priority scheduling method is one in which processes are assigned an external priority. This method is preemptive if newly arriving processes have a higher priority, however, within each of the priority queues, scheduling can be done by FIFO or RR (see above for explaination). If the scheduling within the priority queues is RR, then the method runs cyclicly. If the scheduling is FIFO then the method is chronological or random. It is important to note that the higher the given number, the higher the process's priority is.  
