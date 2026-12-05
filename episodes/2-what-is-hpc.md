---
title: 'What is HPC?'
teaching: 50
exercises: 2
---

:::::::::::::::::::::::::::::::::::::: questions 

- How does a basic HPC cluster work?
- What does an HPC cluster look like?
- How do different kinds of parallelism shape the resources a job needs?

::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: objectives

- List the components of a basic HPC system.
- Distinguish high-throughput, shared-memory, distributed-memory, and accelerator-oriented workloads.
- Explain how a job scheduler allocates shared compute resources.

::::::::::::::::::::::::::::::::::::::::::::::::

<!-- 
The hardware that makes up the cluster. often dedicated to efficiently support different kinds of computing
all clusters need processors - there are different kinds of processors - traditionally CPUs which are very flexible etc but at a cost i.e. resource (space on the chip etc)
people looked at accelerators, e.g. GPU traditionally focused on graphics etc.
data centre GPUs don't even have the parts that would allow you to display stuff on screen

software
doing computation efficiently - tghtly coupled vs embarassingly parallel (most AI things)
-->

## HPC clusters 101
Now that we have a better idea of how HPC can be deployed to answer questions in different scientific fields, let's take a closer look at the software and hardware that make up a cluster.

The previous episode already established that HPC clusters are made up of computers, called nodes, which are connected through a network, typically a high-speed one.
Let's now dig into the different components of an HPC cluster and see how they work together.

HPC clusters generally require the following basic components:

- interactive (or login) nodes, used to access the cluster
- compute nodes, used to run jobs
- storage, where data are stored
- a switch, which connects the login, compute, and storage nodes allowing them to act as a seamless unit. These are usually InfiniBand or other high-speed Ethernet to meet the low-latency, high-bandwidth requirements of HPC clusters.
- cables connecting the different nodes

Let's see how some of these components look like in our own mini HPC cluster:

![Anatomy of our mini HPC cluster.](files/cluster-infographic-small.png)

<!--
explain PoE HATs/CPU/RAM and perhaps how the power distribution unit fits in
-->

The components listed until now are all hardware.
A very important piece of software when working on an HPC cluster is the _job scheduler_.
A job scheduler is essential because the resources of an HPC cluster are finite and the demand on those resources is usually very high.
It keeps the queue, applies site policies such as fair-share limits and reservations, allocates nodes or parts of nodes, and records resource usage.
When submitting a job, users specify resources such as CPUs, memory, GPUs, and the expected runtime.
The scheduler uses those requests and its policies to decide when and where the job can run.
Requesting more resources than needed can increase waiting time, while requesting too little memory or time can cause a job to fail or be stopped.
The scheduler manages access to resources; it does not automatically make a program parallel.
One of the most commonly used job schedulers is Slurm.
The next episode focuses on the practical workflow for submitting and monitoring jobs.

<!-- add more information on filesystems and memory -->

## Different types of HPC

<!--material on HPC types: https://www.hpc-carpentry.org/hpc-python/06-parallel/index.html, https://train.rse.ox.ac.uk/material/HPCu/high_performance_computing/hpc_parallel_intro/01_introduction -->

We've talked about the different hardware components of an HPC cluster that determine the system's computing power, bandwidth and memory storage.
These can be configured in bespoke ways to suit the type of problem at hand.
For example, some problems require a lot of storage space but little CPU, while others may require the opposite.

### High-throughput computing and embarrassingly parallel tasks

Some scientific problems require running the same programme multiple times with different parameters.
Each run is independent of the others and does not need their results, so the runs can be distributed across CPUs or nodes and combined at the end.
This is often called an _embarrassingly parallel_ workload.

It relates to *high-throughput computing*, which emphasises completing many independent jobs rather than making one tightly coupled calculation use as many nodes as possible.
The nodes do not need specialised hardware; they can be similar to ordinary computers.
For these workloads, access to many CPU cores and sufficient storage is usually more important than a very low-latency interconnect.

### Shared-memory parallelism

Other jobs use multiple CPU cores within one node.
Those cores share the node's RAM and may work on different parts of the same data structure, often using threads or OpenMP.
This is _shared-memory parallelism_.
The main resource considerations are the number of cores, available memory, and memory bandwidth on that node.
The high-speed network between nodes is less important because the threads communicate through shared memory.

### Distributed-memory and tightly coupled parallelism

A single calculation may also be split across processes on multiple nodes.
Each process has its own memory, and the processes exchange data and synchronise through the network, often with MPI.
This is _distributed-memory parallelism_; when the calculation depends on frequent communication between processes, it is often called _tightly coupled_.
A high-bandwidth, low-latency interconnect becomes much more important than it is for independent parameter sweeps.
Adding more nodes does not guarantee a proportional speed-up because communication and synchronisation can begin to dominate.

### Accelerator-oriented workloads

GPUs and other accelerators are designed to perform many similar calculations efficiently, particularly operations involving matrices, images, or particles.
They can substantially speed up suitable workloads, but the program has to be written or configured to use them.
Accelerator memory and the cost of transferring data between CPU and accelerator memory can limit the benefit.
A GPU request should therefore match the software and problem size; a job that uses only one CPU thread will not become faster merely because a GPU is allocated.

In practice, a workflow can combine these patterns.
For example, a parameter sweep can run independent simulations on many nodes, while each simulation uses several CPU threads or a GPU.
The appropriate architecture follows from how independent the calculations are, how much data they share, and which operations dominate the runtime.


::::::::::::::::::::::::::::::::::::: challenge 

## Parallelisation scenarios

For each of the following cases, consider how independent the constituent tasks are:

- Number addition
- Search in a database
- Analysis pipeline: read in data, clean, and model it

:::::::::::::::::::::::: solution 

## Solution
 
- Completely independent, as numbers can be added in any order and the outcome is the same
- Fairly independent, but dependent on goal. If the goal is just finding a keyword, a database can be split into multiple chunks that can be searched independently.
- Each individual step may be parallelised, but the steps themselves need to happen sequentially

:::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::

## Visible HPC

A lot of the things we have been discussing can feel a bit abstract.
What does a node look like?
Where is a process happening?
How do these computers communicate to each other?

Below you can see a picture from the Slough Data Centre hosting Imperial's High Performance Computing facilities.

<!--

Photographer
Dave Guttridge

-->

![Imperial's HPC facilities.](files/230620_DG_ICL_Slough_Data-057.jpg){alt='Image of two people standing next to large servers.'}

<!--

Importance of visible HPC - the importance of the thing being there
this is representative of the real world
-->

For better or worse, it is quite rare for researchers and research supporters to visit these facilities and get first-hand experience of what this equipment looks like.

That's where mini HPC clusters like ours come in!
They provide an opportunity for a wider audience to interact with this kind of infrastructure.

Here is a picture of our own mini cluster.

![Mini cluster!](files/mini-cluster.jpg){alt='Image of a little cluster.'}

Clearly, these are very different beasts!
Our cluster is much smaller and, at least somewhat, portable.
However, the design of our cluster is realistic and can help build a visual connection to the real thing.
Let's look at how:

- the rack is 19 inches in width, which is the industry standard
- at only 12U, our cluster is rather short but stack four of them and you get a typical full size rack (48U)!

If we take a closer look at Imperial's HPC facilities, we again see nodes connected by cables!

![Detail of Imperial's HPC facilities.](files/230620_DG_ICL_Slough_Data-211.jpg){alt='Image of a close up of the cluster nodes.'}

This is all about how our cluster _looks_, but let's now talk about what is inside it.
The workhorse of our cluster are 36 Raspberry Pi 5 computers.
Thirty-two of them are used as compute nodes, one as the interactive login node and three as a distributed memory system.
Raspberry Pi computers are a convenient choice for this mini cluster because they are easily available, relatively inexpensive and have a suite of compatible hardware and software, due to their popularity.
The Pis are powered over Ethernet cables, which again are easy to obtain.
In many HPC systems, the nodes will be more high powered than a Raspberry Pi and the interconnects will be more specialised than an Ethernet cable.
In that sense, this system is more closely related to the high-throughput computing type of HPC, not using any specialised equipment.

This is not true of our network switch which is enterprise-level and very similar to what you would see in a real data centre.

::::::::::::::::::::::::::::::::::::: keypoints 

- HPC clusters typically consist of login, compute and storage nodes connected by an interconnect.
- Schedulers allocate shared resources according to user requests and site policies; they do not parallelise programs automatically.
- Independent runs, shared-memory threads, distributed-memory processes, and accelerators have different resource and interconnect requirements.

::::::::::::::::::::::::::::::::::::::::::::::::

