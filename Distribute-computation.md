Due to the environment we used, the code is implemented in a, somehow, specific manner to distribute computations on a pool of machines.

The setting is the following: 

* One central machine (master) that can ssh to a list of available machines (workers)
* No password
* A network drive that is present (mounted) on all machines (master + workers)
* A virtual environment installed on the netw drive to use packages such as sklearn, not always present on workers
* A list of machine + virtualenv (python2 or python3)

Most scripts are using the same pieces of codes that consist in

1. Poll the workers to see if they are alive
2. Storing the list of available workers in a separate file
3. Check if a given worker has a screen session running
4. If not, launch a job in a screen session on a remote machine
5. Repeat


We also wrote a script to check the list of screen sessions running on remote machines. The lines are copied here below:

`    \#!/bin/bash
    
    NARGS=2
    
    if [ $# -ne $NARGS ]
    then
        echo "Usage $(basename $0):<listmachines><username>"
        exit 1
    fi
    
    listm=$1
    usern=$2
    
    while read line
    do
        mac=$(echo $line | awk '{print $1}')
        ns=$(ssh -n $usern@$mac "screen -ls" | egrep -i "socket[s]* in /var/run/screen" | awk '{print $1}')
        if [ -z $ns ]
        then
            echo "No screen on $mac"
        else
            echo "$ns screen(s) on $mac"
        fi
    done < <(cat $listm)`

---
An example of the list machine input file is a tsv file (tab separated values) where the first column contains the name of the machine and the second column the name of the virtual environment to activate.  
> machine1  environment1  
> machine2  environment2  
> machine3  environment1  
> ...