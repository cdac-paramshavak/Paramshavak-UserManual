# Resource Management

This section explains how you interact with the resource manager. It covers information about the resource manager, the definition of nodes within partitions, job policies, scheduler information, the process of submitting jobs to the system, monitoring active jobs and getting useful information about resource usage.

SLURM, which is an open-source workload manager, efficiently allocates computing resources such as CPUs, GPUs, and memory to users' jobs, ensuring optimal resource utilization and job scheduling. SLURM provides features for job submission, monitoring, and management, allowing users to specify job requirements and dependencies. Slurm is a widely used batch scheduler in the top500 HPC list.

## Understanding Slurm

## What is Slurm, and why used?


Slurm (originally Simple Linux Utility for Resource Management) is an open-source workload manager. It does three jobs:

*Resource management*:	Tracks the server's CPUs, memory and GPUs and hands them out to jobs.
*Job scheduling*:	Decides which job runs and when, using a queue, priorities and policies.
*Accounting*:	Records who ran what, for how long, using which resources (via slurmdbd).



## Components in detail

| Daemon | Default Port / Role | Description |
|---|---:|---|
| `slurmctld`| `6817` | **Central manager:** Tracks nodes and jobs, runs the scheduler, and decides which jobs start. |
| `slurmd` | `6818` | **Node agent:** Registers node resources, receives job-launch requests, starts and monitors jobs. |
| `munge` | None *(local socket)* | **Authentication:** Signs and verifies messages so Slurm components can authenticate and trust each other. |
| `slurmdbd` | `6819` | **Accounting gateway:** Receives accounting information from Slurm and communicates with the SQL database. |
| `slurmrestd` | Configurable | **REST API:** Optional service that provides HTTP/REST access to Slurm for web applications and external tools. |




* **`slurmctld`** – The central Slurm controller daemon that runs on the management or controller node. It manages jobs, partitions, node states, scheduling, and resource allocation.
* **`slurmd`** – The Slurm compute-node daemon that runs on each compute node. It receives and executes jobs assigned by `slurmctld` and reports the node status back to the controller.

The `slurmd` daemons communicate with the central `slurmctld` daemon and participate in the hierarchical communication structure used by Slurm. This architecture enables Slurm to efficiently manage jobs and resources across multiple compute nodes.

## Job Priority :

The job's priority at any given time will be a weighted sum of all the factors that have been enabled in the slurm.conf file. Job priority can be expressed as:

**Job Priority:**

````bash

Job_priority =
    site_factor +
    (PriorityWeightAge) * (age_factor) +
    (PriorityWeightAssoc) * (assoc_factor) +
    (PriorityWeightFairshare) * (fair-share_factor) +
    (PriorityWeightJobSize) * (job_size_factor) +
    (PriorityWeightPartition) * (priority_job_factor) +
    (PriorityWeightQOS) * (QOS_factor) +
    SUM(TRES_weight_cpu * TRES_factor_cpu,
        TRES_weight_<type> * TRES_factor_<type>,
        ...)
    - nice_factor
````

All of the factors in this formula are floating point numbers that range from 0.0 to 1.0. The weights are unsigned, 32-bit integers. The larger the number, the higher the job will be positioned in the queue, and the sooner the job will be scheduled. A job's priority, and hence its order in the queue, can vary over time. For example, the longer a job sits in the queue, the higher its priority will grow when the age weight is non-zero.

Age Factor: The age factor represents the length of time a job has been sitting in the queue and eligible to run.

Association Factor: Each association can be assigned an integer priority. The larger the number, the greater the job priority will be for jobs that request this association. This priority value is normalized to the highest priority of all the associations to become the association factor.

Job Size Factor: The job size factor correlates to the number of nodes or CPUs the job has requested.

Nice Factor: Users can adjust the priority of their own jobs by setting the nice value on their jobs. Like the system nice, positive values negatively impact a job's priority and negative values increase a job's priority. Only privileged users can specify a negative value.

Partition Factor: Each node partition can be assigned an integer priority. The larger the number, the greater the job priority will be for jobs that request to run in this partition.

Quality of Service (QOS) Factor: Each QOS can be assigned an integer priority. The larger the number, the greater the job priority will be for jobs that request this QOS.

Fair-share Factor: The fair-share component to a job's priority influences the order in which a user's queued jobs are scheduled to run based on the portion of the computing resources they have been allocated and the resources their jobs have already consumed.
Job Submission¶

We can submit jobs either through a Slurm script or by using the interactive method. Creating a Slurm script is the optimal way to submit a job to the system.

## Submitting Batch Scripts Jobs

**Here is the example of sample slurm script:**

````bash
#!/bin/bash
#SBATCH -N 1            // number of nodes
#SBATCH --ntasks-per-node=1     // number of cores per node
#SBATCH --error=job.%J.err  //  name of error file
#SBATCH --output=job.%J.out     // name of output file
#SBATCH --time=01:00:00     // time required to execute the program
#SBATCH --partition=debug 
#SBATCH --mem=180G

#// To load the package //
source /home/apps/spack/share/spack/setup-env.sh
spack load intel-oneapi-compilers /nizifpn

cd  <Path of the executable>
a.out  (Name of the executable)

````


Submitting a simple standalone job:

This is a simple submit script which is to be submitted

````bash
$ sbatch slurm-job.sh
````
Submit a job with a reservation allocated

Slurm has the ability to reserve resources for jobs being executed by select users and/or select bank accounts. A resource reservation identifies the resources in that reservation and a time period during which the reservation is available. The resources which can be reserved include cores, nodes.

Use the command given below to check the reservation name allocated to your user account
````bash
$ scontrol show reservation
````
If your ‘user account’ is associated with any reservation the above command will show you the same. For e.g. The given reservation name is user_11. Use the command given below to make use of this reservation

````bash
$ sbatch --reservation=user_11 simple.sh
````

## Running Interactive Jobs

Another way to run your job is interactively. You can run an interactive job as follows:

The following command asks for a single core in one hour with the default amount of memory.
````bash

$ srun --nodes=1 --ntasks-per-node=1 --time=01:00:00 --pty /bin/bash -i
````
The command prompt of the allocated compute node will appear as soon as the job starts.

Exit the bash shell to end the job. 


<span style="color:#4DA6FF;">Parameters used in SLURM job script</span>

The job flags are used with the SBATCH command.  The syntax for the SLURM directive in a script is "#SBATCH <flag>".  Some of the flags are used with the srun and salloc commands.

## Common Slurm Batch Script Options

| **Option** | **Syntax** | **Description** |
|------------|------------|-----------------|
| **Partition** | `--partition=<partition_name>` | Specifies the partition (queue) where the job will be submitted. |
| **Time Limit** | `--time=01:00:00` | Sets the maximum wall-clock time for the job. |
| **Nodes** | `--nodes=2` | Requests the number of compute nodes required. |
| **CPUs/Cores** | `--ntasks-per-node=8` | Specifies the number of tasks (CPU cores) to run on each node. |
| **GPU Resources** | `--gres=gpu:2` | Requests two GPUs on GPU-enabled compute nodes. |
| **Account** | `--account=<group-slurm-account>` | Specifies the Slurm account to be charged for the job. |
| **Job Name** | `--job-name="lammps"` | Assigns a name to the job. |
| **Error File** | `--error=<filename_pattern>` | Writes the standard error stream to the specified file. |
| **Output File** | `--output=<filename_pattern>` | Writes the standard output stream to the specified file. |
| **Node List** | `-w`, `--nodelist=<node_list>` | Requests that the job run on specific compute nodes. |
| **Mail Type** | `--mail-type=<type>` | Sends email notifications for events such as `BEGIN`, `END`, `FAIL`, `TIME_LIMIT`, or `ALL`. Multiple values can be separated by commas. |
| **Mail User** | `--mail-user=<email_address>` | Email address that receives notifications specified by `--mail-type`. |
| **Reservation** | `--reservation=<reservation_name>` | Allocates resources from a named reservation. |
| **Validate Script** | `--test-only` | Validates the batch script and estimates the expected start time without submitting the job. |
| **Exclusive Access** | `--exclusive` | Allocates entire compute nodes exclusively for the job. No other jobs will share the allocated nodes. |

**Sample SLURM Scripts for reference**

Script for a Sequential Job

```bash 
#!/bin/bash
#SBATCH -N 1   // number of nodes
#SBATCH --ntasks-per-node=1 // number of cores per node
#SBATCH --error=job.%J.err // name of error file 
#SBATCH --output=job.%J.out // name of output file
#SBATCH --time=01:00:00    // time required to execute the program
#SBATCH --partition=debug 
#SBATCH --mem=180G


#// To load the package //
source /home/apps/spack/share/spack/setup-env.sh
spack load intel-oneapi-compilers /nizifpn

cd  <Path of the executable>
a.out  (Name of the executable)
```

Script for a Parallel OpenMP Job

```bash
#!/bin/bash
#SBATCH -N 1                  // Number of nodes
#SBATCH --ntasks-per-node=48  // Number of core per node
#SBATCH --error=job.%J.err    //  Name of error file
#SBATCH --output=job.%J.out   // Name of output file
#SBATCH --time=01:00:00       // Time take to execute the program 
#SBATCH --partition=debug   
#SBATCH --mem=180G



source /home/apps/spack/share/spack/setup-env.sh
spack load intel-oneapi-compilers //nizifpn  


cd  <path of the executable>
#or 
cd  $SLURM_SUBMIT_DIR //To run job in the directory from where it is submitted


export OMP_NUM_THREADS=48 #//Depending upon your requirement you can change the number of threads. If total number of threads per node is more than 48, multiple threads will share core(s) and performance may degrade)


/home/cdac/a.out  	   #//Name of the executable
```


## Job Submission and Execution Flow


The life cycle at a glance

| # | Stage | Who does it | Job state |
|---|---|---|---|
| 1 | **Submit**: user sends the request | `sbatch` / `srun` / `salloc` | (none yet) |
| 2 | **Validate**: check account, QOS, limits, resource request | `slurmctld` (+ `slurmdbd` data) | (none yet) |
| 3 | **Queue**: job gets an ID and waits | `slurmctld` | `PENDING` |
| 4 | **Prioritize and schedule**: rank the queue, find resources | `slurmctld` scheduler | `PENDING` |
| 5 | **Allocate**: reserve CPUs and memory | `slurmctld` | `RUNNING` (or `CONFIGURING` briefly) |
| 6 | **Launch**: start the job on the node | `slurmd` + `slurmstepd` | `RUNNING` |
| 7 | **Execute**: script and job steps run inside a cgroup | `slurmstepd` | `RUNNING` |
| 8 | **Complete**: exit, cleanup, resources freed | `slurmstepd`, `slurmd`, `slurmctld` | `COMPLETING` then final state |
| 9 | **Account**: record stored | `slurmctld` to `slurmdbd` to MariaDB | final state |
| 10 | **Purge**: forgotten by the controller | `slurmctld` after `MinJobAge` | (`sacct` only) |

---


### Listing Partition

<span style="color:#4DA6FF;">sinfo</span> displays information about nodes and partitions allowing users to view available nodes in the partition within the system.

### Monitoring jobs

Monitoring jobs on SLURM can be done using the command squeue.  The command squeue provides high-level information about jobs in the Slurm scheduling queue (state information, allocated resources, runtime, etc 

!!! success "To monitor job"
    $ squeue

         JOBID  PARTITION   NAME      USER    ST  TIME  NODES  NODELIST(REASON)

          106  debug    slurm-jo   user1   R   0:04    1     cbcn0001

The command `scontrol` provides even more detailed information about jobs and job steps.

It will report more detailed information about nodes, partitions, jobs, job steps, and configuration.

```bash
$ scontrol show job <jobid>
```

!["scontrol command"](assets/img/Resource2.png){ loading=lazy }

Figure: scontrol show job displays specific job information

`scontrol update job <jobid>- set <new attribute value>`

The above command change attributes of submitted job. Like time limit, nodelist, number of nodes, etc. For example:

```bash
scontrol update jobid=106 set TimeLimit=4-00:00:00
```

### Deleting jobs

Use the scancel command to delete active jobs. Users can cancel their own jobs only.

`$ scancel <jobid>`

```bash
$ scancel 135
$ squeue --me
  JOBID PARTITION NAME USER ST TIME NODES NODELIST(REASON)
```

### Holding a job

Use the scontrol command to hold the job.

`$scontrol hold <jobid>`

```
$ squeue
  JOBID PARTITION  NAME    USER   ST      TIME  NODES NODELIST(REASON)
    139 debug   simple  user1  PD      0:00      1 (Dependency)
    138 debug   simple  user1   R      0:16      1  rpcn001
$ scontrol hold 139


$ squeue
  JOBID PARTITION  NAME    USER   ST     TIME  NODES NODELIST(REASON)
    139 debug   simple  user1  PD     0:00      1 (JobHeldUser)
    138 debug   simple  user1   R     0:32      1 rpcn001
```

### Releasing a job

```bash
$ scontrol release 139
$ squeue
  JOBID PARTITION  NAME     USER  ST       TIME  NODES NODELIST(REASON)
    139 debug   simple  user1  PD       0:00      1 (Dependency)
    138 debug   simple  user1   R       0:46      1 rpcn001
```
## Getting Node and Partition details

`scontrol show node <node name>` - shows detailed information about compute nodes.

`scontrol show partition <partition name>`- shows detailed information about a specific partition.


For detailed information about Slurm commands, configuration, scheduling, job management, and administration, refer to the official Slurm documentation:

<a href="https://slurm.schedmd.com/" target="_blank" rel="noopener">
Slurm Documentation
</a>