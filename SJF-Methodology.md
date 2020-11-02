# SJF Methodology:
  **Scenarios 1 and 3:**

    Process:            Arrival Time:          Service Time (cycles/second):    Memory Requirements:   
       P1                     0                          8                           4GB                  
       P2                     0                          4                           2GB                  
       P3                     0                          9                           5GB                  
       P4                     0                          5                           3GB                  
       
       As an example of how the shortest job first scheduling algorithm works for scenarios 1 and 3 please look at the above
       table. The table shows 4 processes that need to be executed by a single processor. For scenarios 1 and 3, the processes all arrive
       at a time of 0.
       
       Scenario 1:
         Each processor has the same speed and memory capacity.
         The first process to be scheduled would be P2, and it would run until completion and would have a turnaround time of 1.33 seconds.
         Time = 1.33 seconds.
         The second process to be scheduled would be P4, and it would also run until completion and would have a turnaround time of 3.00 seconds.
         Time = 3.00 seconds.
         The third process to be scheduled would be P1, and it would run until completion and would have a turnaround time of 5.67 seconds.
         Time = 5.67 seconds.
         The fourth process to be scheduled would be P3, and it would run until completion and would have a turnaround time of 8.67 seconds.
         Time = 8.67 seconds.
         There are no more processes left to schedule, so our scheduler shuts down.
         
          
        Scenario 3:
          Each processor has the same memory capacity.
          P1 and P2 are 2GHz.
          P3 is 3Ghz.
          P4 is 4Ghz.
          
          This would be a similar scenario to scenario 1, the only difference is a change in processor speeds.
          A simple example of this would be to have our four processors execute in the four different processor speeds.
          The scheduler would produce a similar outcome to below:
          
          The first process to be scheduled would be P2, and it would be executed in the first processor and the turnaround time would be 2 seconds.
          Time = 2 seconds.
          The second process to be scheduled would be P4, and it would be executed in the second processor and the turnaround time would be 4.5 seconds.
          Time = 4.5 seconds.
          The third process to be scheduled would be P1, and it would be executed in the third processor and the turnaround time would be 7.17 seconds.
          Time = 7.17 seconds.
          The fourth process to be scheduled would be P3, and it would be executed in the fourth processor and the turnaround time would be 8.29 seconds.
          Time = 8.29 seconds
          There are no more processes left to schedule, so our scheduler shuts down.
          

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

      As you can see from the table above, there are processes that can not be executed in some of the processors. So the process would have to be 
      skipped and wait until a processor that has enough memory capacity to run the process is available. If a process has a smaller service time, but 
      has a large memory requirement, then it may have to wait, and SJF would execute the next process that has the smallest service time and a small 
      enough memory requirement which would allow the processor to execute the process.

  **Scenario 4:**
  
      Process:            Arrival Time:               Service Time:             Memory Requirements:    
       P1                     0                          8                           4GB                  
       P2                     5                          4                           2GB                  
       P3                     8                          9                           5GB                  
       P4                     3                          5                           3GB     
       
       Scenario 4 is different because each process will have a different arrival time. 
       Each processor will have the same speed and same memory capacity.
       The algorithm will look like this:
       
       P1 will be scheduled and executed at time 0.
       P4 will be the next to arrive, at time = 3.
       P1 will continue to execute until its service time is finished.
       This will bring the algorithm to time = 8.
       At this time, P2, P3, and P4 will be ready to be scheduled.
       P2 is executed next until its finished because it has the lowest service time.
       This will bring us to time = 12.
       P3 and P4 still need to be scheduled.
       P4 will be scheduled next, since it has the lowest service time.
       At this point, time = 17.
       Lastly, P3 will be scheduled until its service time has ended.
       
          

**Justification:**

  We chose the shortest job first scheduling algorithm because of the turnaround time advantage over the other algorithms.
If we are able to know how long each process takes, which is the case for three of the four scenarios, we are obviously able
to execute the process with the shortest burst time. This will allow the turnaround time for the shorter processes to be lower
and in turn it should bring down the average system turnaround time. 

  One of the drawbacks of using this algorithm, at least if we don't address it, is the algorithm ignoring both processor speed
and processor memory capacity. We are thinking of adding some sort of priority to address this issue.
