# Overview:

## Data Storage components:
    ### FIFO:
        **Ready Queue:**
            We used a tuple process queue for our ready queue, since a default queue in C++ uses FIFO, we were able to organize
            our processes by adding them to our queue. Once the processes were added to our queue, they were organized for us!

            We used the ready queue to determine which process would be sent to a processor next.
        
        **Result Queue:**
            To be able to view the order, the wait time, and the turnaround time, we stored every process, after it was executed in a 
            tuple process queue. Again, we are working on FIFO, and our results were processes, it only made sense to use a process queue.
            The tuple process queue contained each process, its end time, arrival time, service time, and turnaround time. This made it very
            easy to go over our results.
                
        **Processor:**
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

        **Processes:**
            We made our processes into an object. Our processes contained an arrival time, a service time, a ID, and an end time.
            We also created getters/setters which made the processes mutable. Once we needed data updated in our process we would use 
            one of a setter. 
    ### SJF:
        **Ready Queue:**
            We used a tuple process queue for our ready queue, since a default queue in C++ uses SJF, we were able to organize
            our processes by adding them to our queue via shortest service time. Once the processes were added to our queue,
            they were organized for us!

            We used a struct to find the shortest burst, and it contained a Boolean function, which would compare the burst size 
            of two processes. It would return true if the process with a smaller burst time was before the other process that it was compared
            with.          

            We used the ready queue to determine which process would be sent to a processor next.
        
        **Result Queue:**
            To be able to view the order, the wait time, and the turnaround time, we stored every process, after it was executed in a 
            tuple process queue. Again, we are working on FIFO, and our results were processes, it only made sense to use a process queue.
            The tuple process queue contained each process, its end time, arrival time, service time, and turnaround time. This made it very
            easy to go over our results.
                
        **Processor:**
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

        **Processes:**
            We made our processes into an object. Our processes contained an arrival time, a service time, a ID, and an end time.
            We also created getters/setters which made the processes mutable. Once we needed data updated in our process we would use 
            one of a setter. 
## Pieces of Functionality:
## Code Organization: