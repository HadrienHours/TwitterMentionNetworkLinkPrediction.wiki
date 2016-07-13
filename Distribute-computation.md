Due to the environment we used, the code is implemented in a, somehow, specific manner to distribute computations on a pool of machines.

The setting is the following: 

* One central machine (master) that can ssh to a list of available machines (workers)
* No password
* A network drive that is present (mounted) on all machines (master + workers)
* A virtual environment installed on the netw drive to use packages such as sklearn, not always present on workers
* A list of machine + virtualenv (python2 or python3)

Most scripts are using the same pieces of codes that consists in

1. Poll the workers to see if they are alive
2. Storing the list of available workers in a separate file
3. Check if a given worker has a screen session running
4. If not, launch a job in a screen session on a remote machine
5. Repeat