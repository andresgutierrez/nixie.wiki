Welcome to the nixie wiki!

Nixie employs a global thread pool to run actors. This pool adjusts its size as needed. Under regular conditions, the thread pool maintains a consistent size. From time to time, the scheduler examines the task queue for executable tasks. If it finds that all worker threads are occupied, it initiates a new worker thread.