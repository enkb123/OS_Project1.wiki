The following results occurred with a seed value of 13:
# Process statistics:
* Average Service Time: 964,548,016 cycles
* Average Arrival Time: 1,002,219,798 cycles
* Average Memory: 3GB

# Scheduling statistics:
## FIFO:

### System Turnaround Time:
* Scenario 1: 3,277,503,045 cycles
* Scenario 2: 20,036,001,993 cycles
* Scenario 3: 4,857,204,735 cycles
* Scenario 4: 12,901,683,121 cycles

Discussion: Unsurprisingly, there is a higher total turnaround in scenario 2, where the processes were limited to certain processors based upon memory constraints. It is also to be expected that scenario four, where the arrival time of the processes comes into play, that the total turnaround time would be greater than the two cases where the processes were not restricted by memory nor arrival time. It is significant that even though scenario 4 has a higher turnaround time than 1 or 3, i is nowhere close to the number of cycles in scenario 2. Scenario 3 has some processors that function fasted than others, however it is important to note that the processors function in cycles/second while the turnaround time was calculated in cycles. This explains the discrepancy between the expected lower turnaround time and the actully calculated turnaround time. The trends in system turnaround time continue throughout the average process turnaround time and average process wait time. 


### Average Process Turnaround Time:
* Scenario 1: 1,938,463,631 cycles
* Scenario 2: 6,920,126,035 cycles
* Scenario 3: 2,044,069,371 cycles
* Scenario 4: 5,715,511,837 cycles

### Average Process Wait Time:
* Scenario 1: 973,915,614 cycles
* Scenario 2: 5,955,578,019 cycles
* Scenario 3: 1,079,521,354 cycles
* Scenario 4: 4,750,963,821 cycles

### Number of context switches:
* Scenario 1: 50
* Scenario 2: 50
* Scenario 3: 50
* Scenario 4: 50

Discussion: Because FIFO is nonpreemptive, the number of context switches is limited to the number of processes in the system. 

### Order of processes:
* Scenario 1: 0-49 chronological
* Scenario 2: 0-49 chronological
* Scenario 3: 0-49 chronological
* Scenario 4: 12, 6, 25, 48, 44, 29, 45, 16, 41, 21, 26, 17, 31, 18, 34, 40, 20, 46, 1, 42, 22, 10, 32, 35, 7, 39, 43, 0, 14, 19, 15, 37, 38, 9, 3, 13, 30, 27, 47, 36, 2, 28, 49, 23, 33, 5, 11, 8, 4, 24

Discussion: The FIFO used in this program was chronological, thus in the scenarios where arrival time did not come into play, the processes that went in first were the first to come out. Because this simulator is process driven and not driven by an outside timer, it is difficult to calculate if, for example, process 2 completed before process 1 because it had a shorter runtime and was on a different processor. When arrival time is considered the processes finish in the order of their arrival times. 



## SRT:

### System Turnaround Time:
* Scenario 1: 3,483,537,443 cycles
* Scenario 2: 20,202,203,972 cycles
* Scenario 3: 5,163,265,729 cycles
* Scenario 4:

Discussion: For the first three scenarios, SRT behaves like SJF, and similar to FIFO, because arrival times are not considered. Thus, it is reasonable that the scenario where the processes are limited by processor memory size is where the longest turnaround time would occur. 


### Average Process Turnaround Time:
* Scenario 1: 1,848,313,319 cycles
* Scenario 2: 4,712,573,509 cycles
* Scenario 3: 1,960,182,617 cycles
* Scenario 4:

### Average Process Wait Time:
* Scenario 1: 883,765,303 cycles
* Scenario 2: 3,748,025,493 cycles
* Scenario 3: 995,634,601 cycles
* Scenario 4:

### Number of context switches:
* Scenario 1: 50 
* Scenario 2: 50
* Scenario 3: 50
* Scenario 4:

Discussion: Because the SRT behaves similarly to SJF when arrival times are not considered, it is not preemptive and therefore the number of context switches is regulated to the number of processes in the system. 

### Order of processes:
* Scenario 1: 10, 28, 38, 3, 9, 17, 22, 37, 36, 13, 27, 49, 7, 24, 43, 42, 46, 29, 21, 41, 40, 6, 44, 23, 35, 31, 2, 26, 16, 8, 18, 30, 32,   0, 14, 45, 15, 11, 5, 19, 4, 25, 34, 1, 39, 47, 12, 48, 33, 20
* Scenario 2: 10, 28, 38, 3, 9, 17, 22, 37, 36, 13, 27, 49, 7, 24, 43, 42, 46, 29, 21, 41, 40, 6, 44, 23, 35, 31, 2, 26, 16, 8, 18, 30, 32, 0, 14, 45, 15, 11, 5, 19, 4, 25, 34, 1, 39, 47, 12, 48, 33, 20
* Scenario 3: 10, 28, 38, 3, 9, 17, 22, 37, 36, 13, 27, 49, 7, 24, 43, 42, 46, 29, 21, 41, 40, 6, 44, 23, 35, 31, 2, 26, 16, 8, 18, 30, 32, 0, 14, 45, 15, 11, 5, 19, 4, 25, 34, 1, 39, 47, 12, 48, 33, 20
* Scenario 4:

Discussion: When arrival times are not considered SRT finishes in the order in which the shortest times occur, hence the same order of processes in all the scenarios where arrival times are not considered. 

## Comparisons:

### System Turnaround Time
![Comparison of System Turnaround Time](https://user-images.githubusercontent.com/60800120/163285487-279b42ef-0673-4566-ae75-d0774d86b33f.png)

This graph shows the difference in system turnaround time for FIFO and SRT in each scenario. While the differences appear miniscule, the magnitude of cycles in the system means that there is a significant difference in system cycles for each scheduling method. 

### Process Turnaround Time
![Comparison of Average Process Turnaround time](https://user-images.githubusercontent.com/60800120/163283929-33cb7f46-30f3-4043-91fe-9dbed913cf56.png)

This graph shows the difference between average process turnaround times for each of the four scenarios and for the two selected scheduling methods. The graph clearly shows that SRT has less of an average turnaround time, in cycles, than the FIFO sceduling method. This graph also displays the differences in turnaround times for each scheduling method in different scenarios. Note that although the 3rd scenario has more cycles than the 1st scenario, if the graph were to be done in cycles per second, the 3rd scenario would take less time because certain processors are faster.  
### Process Wait Time
![Comparison of Average Process Wait Time](https://user-images.githubusercontent.com/60800120/163284346-c4663d7f-1b7a-43a8-9812-2f246ab54def.png)

This graph shows the difference between average wait times for each of the four scenarios and for the two selected scheduling methods. SRT has lower wait times than FIFO, which is to be expected since, in the first three scenarios it is essentially the non-preemptive SJF, which will always incur the smallest wait times when arrival times are not taken into consideration. Although the difference between the average wait times of FIFO and SJF appears small, consider the magnitude of cycles on the vertical axis. It is interesting that the wait time of scenario four is less than the wait time for scenario two, however this could be explained by the fact that processes in scenario two have to wait longer for a processor that fulfills their memory requirements, whereas in scenario four, the processes arrive at different times.

