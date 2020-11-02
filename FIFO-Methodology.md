 # FIFO Methodology:

  **Scenarios 1 and 3:**
    
     Process:            Arrival Time:      Service Time (cycles/second):    Memory Requirements:      
       P1                     0                          8                           4GB                  
       P2                     0                          4                           2GB                  
       P3                     0                          9                           5GB                  
       P4                     0                          5                           3GB                  
       
       As an example of how the first-come, first served scheduling algorithm works for scenarios 1 and 3 please look at the above
       table. The table shows 4 processes that need to be executed by a single processor. For scenarios 1 and 3, the processes all arrive
       at a time of 0.
       
       Scenario 1:
         Each processor has the same speed and memory capacity, so we would not set priority to the higher memory requirements.
         The first process to be scheduled would be P1, and it would run until completion and the turnaround time = 2.67 seconds.
         Time = 2.67 seconds.
         The second process to be scheduled would be P2, and it would also run until completion and the turnaround time = 4 seconds.
         Time = 4 seconds.
         The third process to be scheduled would be P3, and it would run until completion and the turnaround time = 7 seconds.
         Time = 7 seconds.
         The fourth process to be scheduled would be P4, and it would run until completion and the turnaround time = 8.67.
         Time = 8.67 seconds.
         There are no more processes to schedule, so the scheduler shuts down.
         

        Scenario 3:
          Each processor has the same memory capacity.
          P1 and P2 are 2GHz.
          P3 is 3 GHz.
          P4 is 4GHz.
          
         This would be a similar scenario to scenario 1, the only difference is the scheduler changes the processor speed. 
         to replicate this, each process will be run at a different processor speed. The results scheduler will look similar
         to the example results below:
          
         The first process to be scheduled would be P1, and it would be executed by the first processor, the turnaround time would be 4 seconds.
         Time = 4 seconds.
         The second process to be scheduled would be P2, and it would be executed by the second processor, the turnaround time would be 6 seconds.
         Time = 6 seconds.
         The third process to be scheduled would be P3, and it would be executed by the third processor, the turnaround time would be 9 seconds.
         Time = 9 seconds.
         The fourth process to be scheduled would be P4,and it would be executed by the fourth processor, the turnaround time would be 10.25 seconds.
         Time = 10.25 seconds.
         There are no more processes to be scheduled, so the scheduler shuts down.
          
  **Scenario 4:**
  
      Process:            Arrival Time:               Service Time:             Memory Requirements:    
       P1                     6                          8                           4GB                  
       P2                     3                          4                           2GB                  
       P3                     2                          9                           5GB                  
       P4                     4                          5                           3GB     
       
       Scenario 4 is different because each process will have a different arrival time. 
       Each processor will have the same speed and same memory capacity.
       The algorithm will look like this:
       
       P3 will be scheduled and executed time 2.
       P3 will be executed until completion, and it would be executed by the processors, the turnaround time would be 3 seconds.
       Time = 5 seconds.
       Once P3 has been executed,  P2 and P4 will be ready to schedule at time = 5.
       P2 will be scheduled next, since it has the shortest service time and it will run until completion, the turnaround time would be 6 seconds.
       Time = 9 seconds.
       At time = 9, P1 and P4 still need to be scheduled.
       P4 will be scheduled next, since it arrives in the ready queue before P4 and will run until completion, the turnaround time would be 6.67 seconds.
       Time = 10.67 seconds.
       P1 will be scheduled and executed last, at time = 10.67 seconds and will run until completion, the turnaround time would be 7.33 seconds.
       Time = 13.33 seconds
       There are no more processes to run, so the scheduler will shut down.


 **Justification**
        We have decided to use FIFO, since it is the simplest to code and it works well with processes that have long service time. Since our service 
        time range is between 10 * 10^6 cycles to 10 * 10^12 cycles, this is a fairly large service time range. FIFO seemed appropriate to us for this 
        reason.