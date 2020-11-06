# Overview
  All results were done with a seed of 1 on the same machine sequentially. The output of the program was then converted to a CSV file to make it more easily inspectable.

# Comparison of Total System Turnaround Time:

* ## Scenario 1

  * ### FIFO 
  
    * FIFO's total turnaround time was 1.1768E+15 cycles.
 
  * ### SJF 
    
    * SJF's total turnaround time was 8.1308E+14 cycles

  As would most likely be suspected, FIFO fares worse in this scenario than SJF. In this case, FIFO takes 44.7% longer than SJF.

* ## Scenario 2

  * ### FIFO
    
    * FIFO's total turnaround time was 1.8810E+15 cycles

  * ### SJF 

    * SJF's total turnaround time was 1.1585E+15 cycles

  Similarly to scenario 1, FIFO took far longer than SJF. However, the gap between them has widened, with FIFO taking 62.4% longer than SJF in this scenario - the largest gap of the four.

* ## Scenario 3

  * ### FIFO
  
   * FIFO's total turnaround time was 1.3011E+15 cycles

  * ### SJF 
   
   * SJF's total turnaround time was 8.6271E+14 cycles

  Like the previous scenarios, SJF had a large lead over FIFO with the disparity between the two falling between Scenarios 1 and 3 since FIFO was 50.8% slower than SJF for this scenario.

* ## Scenario 4

  * ### FIFO
  
   * FIFO's total turnaround time was 1.1133E+15 Cycles

  * ### SJF 

   * SJF's total turnaround time was 8.4763E+14 Cycles

  In scenario 4 FIFO fared worse than SJF, just like in scenarios 1, 2, and 3. However, the gap between the two was the smallest it had been with FIFO only being 31.3% slower than SJF. The main reason for this improved performance is most likely due to FIFO not being as negatively impacted from not knowing all the processes as SJF. This is because there are no real decisions that need to be made in FIFO, while the decisions that SJF might make while there is an incomplete list of processes might not be the overall best decision in the overall scheme of the program.

# Comparison of Average Process Wait Time and Average Turnaround Time:

* ## Scenario 1

  ![FIFO vs SJF Scenario 1](https://user-images.githubusercontent.com/37427435/98414837-16f8b980-204a-11eb-88ca-0c767c71f51a.png)

  As illustrated by the graphs, SJF had dramatically lower average wait times (blue) and turnaround times (red) than FIFO. Additionally, the average turnaround time for SJF is actually lower than the average wait time of FIFO.

* ## Scenario 2

  ![FIFO vs SJF Scenario 2](https://user-images.githubusercontent.com/37427435/98414871-26780280-204a-11eb-89ee-2cefe17a1864.png)
 
  The graph for scenario 2 was overall quite similar to that of scenario 1. The one major takeaway from this graph is that SJF's scenario 2 average turnaround and wait times are actually quite close to the turnaround and wait times of FIFO in scenario 1. Additionally, the gap between turnaround and wait times are closer in scenario 2 than they are in scenario 1. 

* ## Scenario 3

  ![FIFO vs SJF Scenario 3](https://user-images.githubusercontent.com/37427435/98414908-355eb500-204a-11eb-99cf-ab353d51ba55.png)
  
  Scenario 3's graph plays out similarly to the graphs of the other prior scenarios. Scenario 3 overall was shorter than scenario 2, but still longer than scenario 2. The gap between wait time and turnaround time are similar to that of scenario 1.

* ## Scenario 4

  ![FIFO vs SJF Scenario 4](https://user-images.githubusercontent.com/37427435/98414933-3f80b380-204a-11eb-986d-81d82f5befc2.png)

  While scenario 4's graph displays the same trends overall as the other three graphs, one interesting thing was that scenario 4 actually lead to a reduction in average turnaround time for FIFO but a slight increase in time for SJF. This is most likely due to the fact that FIFO more easily adapts to receiving new processes, while SJF might end up making decisions that are not the best overall even if they are the best currently. Despite this difference in turnaround times wait times between scenario 1 and 4 look quite similar. 
        
        
# Comparison of Process Schedule Ordering:

 Here we would depict multiple Gant charts for each scenario, depending on how many times we run each scenario. A table could also be beneficial depicting which process went first, its arrival time, wait time, turnaround time, seed values, and when it finishes. A graph may be necessary to show/explore our findings and this section will most likely be where the bulk of our findings are. This table would allow us to easily compare the four scenarios and highlight/discuss any important findings.

* ## Scenario 1

  * ### FIFO
  
     The order for FIFO was 2, 1, 0, 3, 5, 4, 8, 6, 7, 10, 11, 14, 9, 12, 15, 13, 17, 18, 16, 19, 21, 20, 25, 22, 26, 24, 27, 30, 29, 28, 23, 33, 31, 32, 35, 34, 36, 37, 39, 38.
     
     This makes sense for FIFO, as this is mostly in numerical order, with the only variance being due to the length of a process (such as 2 finishing before 1 or 0).

  * ### SJF 
 
     The order for SJF was 30, 14, 26, 2, 25, 29, 10, 27, 36, 24, 5, 33, 28, 37, 11, 17, 8, 18, 15, 35, 39, 6, 34, 1, 12, 7, 21, 38, 16, 31, 22, 32, 20, 4, 0, 23, 3, 13, 19, 9.

     This massive diversion from numerical order aligns with SJF's strategy of sorting the processes in ascending order of service time. Every process finishes after a process who's service time is lower than it's own and the smallest service time is processed first.

* ## Scenario 2

  * ### FIFO

    The order for FIFO was 2, 10, 4, 0, 3, 5, 13, 15, 25, 1, 33, 6, 36, 7, 32, 8, 9, 11, 12, 20, 14, 35, 16, 39, 17, 18, 19, 21, 22, 23, 24, 26, 27, 28, 29, 30, 31, 34, 37, 38. 

    This order is more distinct from pure numerical order than the FIFO was in scenario 1, but it still is overall in numerical order. The increased amount of changes from strict numerical order is mainly due to the memory requirements. After process 32 completes, there are no more processes that can be completed on Processor 1 or 2. This is why 32 is performed so much earlier than the numbers around it, since Processor 1 and 2 had to search for a process small enough to be completed, and ended up looking towards the end of the list.

  * ### SJF 

    The order for SJF was 30, 14, 2, 26, 25, 10, 29, 36, 33, 5, 27, 15, 24, 11, 28, 32, 35, 37, 4, 39, 17, 3, 8, 6, 13, 18, 7, 34, 20, 1, 12, 9, 21, 38, 16, 31, 22, 0, 23, 19. 

    This order is even further from numerical order than SJF was in the first scenario. For example, the first process to enter the system was the third to last to complete. This is because, in addition to sorting by time, the system had to also filter the processes into an appropriately sized processor. One interesting detail is that, since service time is a factor, it took further into the list for SJF to run out tasks for Processors 1 and 2. While FIFO ran out in the 15th process, SJF ran out at its 25th process. 

* ## Scenario 3

  * ### FIFO

    The order for FIFO was 2, 3, 5, 1, 4, 0, 6, 8, 10, 11, 7, 14, 12, 16, 15, 13, 9, 17, 18, 21, 19, 24, 20, 23, 25, 26, 27, 30, 29, 28, 22, 33, 31, 36, 35, 37, 34, 32, 39, 38.

    This order is quite close to the order for FIFO in scenario 1, and in some sections is identical. The main differences are due to the fact that some processes finished slower than they did in scenario 1 due to being assigned to a slower processor.

  * ### SJF 

    The order for SJF was 30, 26, 14, 2, 25, 29, 27, 10, 5, 24, 36, 28, 37, 33, 17, 11, 8, 15, 18, 39, 6, 35, 12, 1, 34, 21, 7, 38, 31, 16, 32, 20, 22, 23, 0, 4, 13, 3, 19, 9.

    Similarly to FIFO, the order for scenario 3 was quite similar to scenario 1's order. The same factors of some processes just being assigned to a slow processor still apply. However the displacements seem to be smaller, most likely due to having the system focus short jobs first make it so that if a process is on a slower processor, it is not on for as long.

* ## Scenario 4

  * ### FIFO

    The order for FIFO was 0, 1, 2, 3, 4, 6, 7, 10, 5, 8, 9, 13, 12, 11, 17, 15, 14, 19, 20, 18, 21, 16, 23, 22, 24, 25, 26, 27, 30, 29, 32, 28, 31, 33, 37, 38, 34, 36, 39, 35.

    This is scenario has the order the closest to numerical order that FIFO has been. This is mainly shown in the fact that the first five processes that were completed were in numerical order - the only time where process 0 finished first for FIFO.

  * ### SJF 

    The order for SJF was 0, 37, 38, 19, 17, 20, 1, 2, 30, 3, 10, 13, 18, 7, 21, 33, 39, 12, 15, 34, 6, 27, 25, 23, 32, 14, 40, 26, 9, 8, 36, 35, 31, 29, 22, 24, 11, 4, 5, 28.
     
    Similar to FIFO, this was the only scenario for SJF where process 0 finished first. This order also illustrates how not knowing which processes are going to be in the system can lead to suboptimal decisions for SJF. For example, the shortest process, process 30, is the ninth process to be completed because processes that would typically have been completed after process 30, such as process 20 or process 1, had arrived earlier and thus were already in the queue and processors before process 30 had the chance to move to the front.