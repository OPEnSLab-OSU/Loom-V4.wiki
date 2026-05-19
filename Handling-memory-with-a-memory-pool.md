Using a single-source memory manager provides significant advantages for both static and dynamic memory allocation. In Loom, a memory pool safely allows efficient dynamic allocation of memory chunks for handling sensor data and data transmissions.

Traditionally, these data types are managed using a large statically allocated buffer, combined with bounds checking to prevent overflow into adjacent memory. While effective, this approach requires careful sizing upfront and can either waste memory or risk overflow if underestimated.

With a memory pool (mempool), this constraint is largely eliminated. Memory can be allocated dynamically as needed, reducing the need to predict buffer sizes in advance and minimizing the risk of overflow-related issues. This leads to more flexible and safer memory usage, especially in systems with variable data loads.

The mempool manager, MemPool.hpp, is responsible for all memory pool operations. It is designed to be both easy to use and highly transparent for debugging, providing insight into allocation behavior and memory usage.

Although static allocation outside the mempool is still possible, it is discouraged for large buffers (greater than 500 bytes). The mempool reserves a substantial portion of SRAM at compile time (~10KB [8KB arena + 2KB Metadata]), so excessive static allocation can quickly exhaust available memory.

For more detailed information: (https://en.wikipedia.org/wiki/Memory_pool)


## Demonstration of RAII/RAID Leases
The following video demonstrates a LoomJsonDocument and automated resource destruction for a lease that has gone out-of-scope. Skip to ~30s for outputs. 

Read more about RAII here, https://en.cppreference.com/cpp/language/raii 

[![Implementation Demonstration](https://img.youtube.com/vi/opJlronoq5A/0.jpg)](https://youtu.be/opJlronoq5A)

## Reliability Tests
<img width="1083" height="291" alt="image" src="https://github.com/user-attachments/assets/4b1d5f93-d4de-4876-ad1c-75a903c05c87" />

_The above test has been ran for 72 hours with mock sample data and a broken RTC. We use an ArduinoJsonDoc allocated with the mempool to perform the R/W ops._
