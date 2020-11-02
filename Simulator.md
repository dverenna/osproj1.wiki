

## Data Storage Components:

    FIFO:

        Ready Queue:
            We used a process queue for our ready queue, since a default queue in C++ uses FIFO, we were able to organize
            our processes by adding them to our queue. Once the processes were added to our queue, they were organized for us!

            We used the ready queue to determine which process would be sent to a processor next.
        

        Result Queue:
            To be able to view the order, the wait time, and the turnaround time, we stored every process, after it was executed in a 
            process queue. Again, we are working on FIFO, and our results were processes, it only made sense to use a process queue.
            The process queue contained each process, its end time, arrival time, service time, and turnaround time. This made it very
            easy to go over our results.
                
        Processor:

            Processor Speed: 

            Processor speed is stored in a long long int. 
                A long long integer can store a number from 0 to 18,446,744,073,709,551,615.
                This allows us to be worry free when it comes to storing the processor speed without overflowing the variable. 

                Processor speed is used to determine how quickly a processor will execute a process.                

            Processor Memory Capacity:

                Memory capacity is stored as an integer.
                Since memory capacity can range from 1 to 8, using an integer is a safe bet.

                Memory capacity is used to determine if a processor has the memory capacity to execute
                a process.
    
            Processor Time:

                To store the time each processor uses we used another long long integer.
                We did this because of how large the service could be. Since the maximum
                service time could be 10 * 10^12, and a long long integer can store above 10 * 10^15,
                we would not have to worry about any overflow in these variables.
                
                Processor time is used to store how much time each processor uses to complete x
                amount of the 40 tasks.

        Processes:

            We made our processes into an object. Our processes contained an arrival time, a service time, a ID, and an end time.
            We also created getters/setters which made the processes mutable. Once we needed data updated in our process we would use 
            one of a setter. 
    SJF:

        Ready Queue:

            We used a struct to find the shortest burst, and it contained a Boolean function, which would compare the burst size 
            of two processes. It would return true if the process with a smaller burst time was before the other process that it was compared
            with.            

            We used a priority process queue for our ready queue, by writing our comparator structure we were able to organize
            our processes when adding them to our queue via shortest service time. Once the processes were added to our queue,
            they were organized for us!          

            We used the ready queue to determine which process would be sent to a processor next.
        
        Result Queue:

            To be able to view the order, the wait time, and the turnaround time, we stored every process, after it was executed in a 
            tuple process queue. Again, we are working on FIFO, and our results were processes, it only made sense to use a process queue.
            The tuple process queue contained each process, its end time, arrival time, service time, and turnaround time. This made it very
            easy to go over our results.
                
        Processor:

            Processor Speed: 

            Processor speed is stored in a long long int. 
                A long long integer can store a number from 0 to 18,446,744,073,709,551,615.
                This allows us to be worry free when it comes to storing the processor speed without overflowing the variable. 

                Processor speed is used to determine how quickly a processor will execute a process.                

            Processor Memory Capacity:

                Memory capacity is stored as an integer.
                Since memory capacity can range from 1 to 8, using an integer is a safe bet.

                Memory capacity is used to determine if a processor has the memory capacity to execute
                a process.
    
            Processor Time:

                To store the time each processor uses we used another long long integer.
                We did this because of how large the service could be. Since the maximum
                service time could be 10 * 10^12, and a long long integer can store above 10 * 10^15,
                we would not have to worry about any overflow in these variables.
                
                Processor time is used to store how much time each processor uses to complete x
                amount of the 40 tasks.

        Processes:

            We made our processes into an object. Our processes contained an arrival time, a service time, a ID, and an end time.
            We also created getters/setters which made the processes mutable. Once we needed data updated in our process we would use 
            one of a setter. 

## Pieces of Functionality:
 
        FIFO:

           The first thing our FIFO algorithm does is checks if the current processor is set to our placeholder. If it is set to our placeholder, then 
           the next process is moved from the ready queue into the processor with a placeholder in it. If the algorithm is executing on scenario two, 
           then there will be a check to see if the processor has enough memory to execute the process. Once this is done, the cycle counter is 
           incremented based on processor speed, and the current remaining time of the process is calculated. After this, the current remaining time is 
           decremented by the remaining time clock of the processor. If the processor is not completed at this point, the new remaining time is updated 
           into the processor. If the process is completed, the end time is calculated and added into the process and the process is put into the result 
           queue. A placeholder is put back into the processor. Once 40 iterations of this have occurred, the results are printed onto the screen.

        SJF:

           While the 40 processes haven't been completed, the processors check if it has a placeholder in it which means the processor is waiting for a 
           process to be added. If there is a placeholder in the processor, a process is moved off of the ready queue and into the processor. The process 
           will be in the front of the ready queue and will have a smaller memory requirement then the processors memory capacity. The next step is to 
           increment the cycle counter by the processor speed, and get the current remaining time and the process object that is currently being executed 
           on the CPU. Next the current remaining time is decremented by the clock speed of the processor. If the processor is not complete, then the 
           processor is updated with the new remaining time, and is executed again for another processor cycle. If the process is complete, the end time 
           is set in the process, the process is put into the result queue, and the clock is rolled back to the final cycle of the process. We then put a 
           placeholder in our processor and continue this until we have reached for processes.


## Code Organization:

    Our code is organized in three large pieces FIFO, menu, and SJF.

        FIFO:

            Within FIFO we initiate the processor speed and the processor memory requirements.
            The next block of code initiates our ready queue, result queue, and our process counter.
            Next we ask the user for their desired seed and continue onto create our four processor placeholders.
            After that, we fill the 40 processes.
            Now that everything has been initiated, we enter our algorithm. This starts at line 125 and continues until line 295.
            After all 40 processes have been executed, we print the ready queue.

        Menu:

            The first line of our menu asks the user if they'd like to use FIFO or SJF.
            The user is then told if they'd like to quit, they need to type -1.
            If the user types 1, then the code executes the FIFO function.
            Before the FIFO function is executed, the user is asked which scenario they'd like to execute
            The scenario results are printed.

            If the user enters 2 when asked which simulator they'd like to use, the SJF function is executed.
            Before this, the user is asked which scenario they'd like executed.
            Once the user chooses their scenario, the results are printed onto the screen.

        SJF:

            Processor speed, memory capacity, and timer are initiated.
            Our ready and result queues are initiated next. 
            Once these are initiated, we ask the user for their desired seed.
            Next we create our processors and put placeholders into them.
            After this, we fill our 40 processes.
            Our algorithm starts on line 371 and ends on line 537.
            Once all of our processes have been executed, we print out the results. 