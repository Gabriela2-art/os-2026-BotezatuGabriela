# Laboratory Work No. 17: Threads Share Memory, and Race (Linux)

Student: Botezatu Gabriela  
Group: FAF-243  

## Part 1 – Shared and Racing: Observe Answers

### 1. Thread 2 prints a non-zero counter at the start. What does that prove about the memory of the two threads?

This shows that both threads share the same address space and access the same global variable `counter`. When thread 2 starts with a non-zero counter, thread 1 has already modified the variable. The threads do not have separate copies of `counter` and do not need inter-process communication to access it.

### 2. Why is the final counter less than 2000000, and different each run? Explain with the three steps of counter++.

The operation `counter++` is not atomic. It consists of three logical steps:

1. Read the current value of `counter` into a register.
2. Add one to the value.
3. Write the new value back to memory.

If both threads read the same value, for example 5, they both calculate 6 and write 6 back to memory instead of producing 7. One increment is therefore lost. Without synchronization, the operations can overlap differently depending on thread scheduling, which explains why the observed final counter can be less than 2,000,000 and vary between runs. In C, this unsynchronized data race causes undefined behavior.

## Part 2 – Make It Worse, Then Think: Observe Answer

### 3. In one sentence: what single idea would stop the lost updates?

Use mutual exclusion with a shared mutex to protect accesses to `counter`, ensuring that only one thread at a time executes the `counter++` critical section.
