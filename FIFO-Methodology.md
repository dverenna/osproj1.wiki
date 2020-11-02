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

  **Scenario 2:**

    Process:            Arrival Time:          Service Time (cycles/second):    Memory Requirements:   
       P1                     0                          8                           4GB                  
       P2                     0                          4                           2GB                  
       P3                     0                          9                           5GB                  
       P4                     0                          5                           3GB   

    Scenario 2 is different from the other scenarios because a processor won't be able to run a process if the processor doesn't have the memory 
    capacity. 
    All four processors have a speed of 3GHz.
    P1 and P2 have a memory capacity of 2GB.
    P3 has a memory capacity of  4GB.
    P4 has a memory capacity of 8GB.

    To show how memory capacity of a processor affects the execution, please check the table below:
        Process:             Processor #1:           Processor #2:            Processor #3:             Processor #4:             
          P1                Not Executable          Not Executable            Executable                Executable
          P2                 Executable              Executable               Executable                Executable
          P3                Not Executable          Not Executable           Not Executable             Executable
          P4                Not Executable           Executable               Executable                Executable

     As you can see from the table above, there are processes that can not be executed in some of the processors. So the process would have to be skipped 
     and wait until a processor that has enough memory capacity to run the process is available. If a process has a smaller arrival time, but has a large 
     memory requirement, then it may have to wait, and FIFO would execute the next process that has the smallest arrival time and a small enough memory 
     requirement which would allow the processor to execute the process.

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