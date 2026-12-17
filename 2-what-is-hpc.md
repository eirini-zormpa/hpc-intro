---
title: 'What is HPC?'
teaching: 40
exercises: 1
---

:::::::::::::::::::::::::::::::::::::: questions 

- How does a basic HPC cluster work?
- What does an HPC cluster look like?
- What different types of HPC "workload" exist?

::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: objectives

- List the components of a basic HPC system.
- Understand the different types of parallel computation that HPC platforms can handle.

::::::::::::::::::::::::::::::::::::::::::::::::

## HPC clusters 101
Now that we have a better idea of how HPC can be deployed to answer questions
in different scientific fields, let's take a closer look at the hardware and
software that make up a High-Performance Computing cluster. 

The previous episode already established that HPC clusters are made up of
multiple computers, called nodes, which are all connected together through a
network, typically a high-speed one.

Let's now dig into the different components of an HPC cluster and see how they
work together.

::::::::::::::::::::::::::::::::::::: callout

## Why knowing the basics of HPC infrastructure is important

HPC platforms are now often very large.
They can consume lots of power, require specialist cooling infrastructure and be extremely heavy, meaning they need to be housed in buildings designed specifically to support hosting HPC hardware (such buildings are generally known as data centres).
While many universities and research organisations have traditionally housed their computing infrastructure on-site, this is increasingly uncommon, with resources now often hosted in remote data centres that are physically located some way away, potentially even in a different country.

This means that many people never actually see the HPC resources they are using.
They interact with these resources through a terminal window on their laptop or desktop - exactly the same terminal window they might use to interact locally with their laptop to list files, run commands, etc.

Understanding the resource, what different aspects of its specification mean and why it works in a certain way can be rather difficult if you have no idea of what such a platform looks like, what different parts it's made of and how it's connected together.

We therefore believe that having some idea of the parts that make up an HPC system, what they do and how they're connected is important to be able to understand challenges that you (or the user(s) you're supporting) may face when running code on HPC infrastructure.

::::::::::::::::::::::::::::::::::::::::::::::::

HPC clusters will generally consist of at least the following basic components:

- **Computers** (servers that are assigned different functions with in the cluster)
    - interactive (or login) nodes, the computer(s) that end users connect to
      in order to access and use the cluster
    - compute nodes, used to run computational tasks (known as _jobs_).<br/><br/>

- **Storage** (multiple disks where user data and software are stored - this
  storage may itself be embedded within other computers).

- One or more **network switches** - devices that connect all the computers in the
  cluster (e.g. the login, compute, and storage nodes) together via cable,
  allowing them to communicate and act as a seamless unit.
  There are many different types of networking that may be used in clusters and it's not uncommon for multiple network hardware to be used for different tasks
    - Ethernet - this is a version of the same type of networking used in your home WiFi or wired network, although higher performance variants that can transfer more data in a given time period are generally used.
    - InfiniBand or other specialist "low-latency" networking, used for certain types of computations that require a lot of communication between nodes (more on this below).<br/><br/>

- **Power Distribution Units (PDUs)** - units that take power from the mains
  and split this out into many sockets that a number of computers can connect
  into. These units may also offer remote management, e.g. so someone located
  elsewhere can remotely turn power sockets on and off.

- **Cables** connecting networking, power and potentially other services to
  each computer.

- **Compute racks** - tall, metal, cupboard-like units built to specific,
  standard dimensions into which multiple servers can be placed.

Since we can't bring an actual full-size HPC system to show you as part of this
course, we instead have our mini HPC cluster to give you at least some idea of
what the different elements of an HPC system look like, how they're structured
and how they communicate with each other.

Let's see what some of these components look like in our own mini HPC cluster:

![Diagram: Anatomy of our mini HPC cluster.](files/cluster-infographic-small.png)

We'll now look at the parts of the cluster in a little more detail.

#### Casing

The mini HPC cluster is housed in a case that meets the specifications of a
standard data centre rack. These racks are known as 19-inch racks (the width of
the devices that fit into it).

Racks can come in different heights but the
most common is between 42 and 45 "U" where "U" is unit. This standard unit
height is the basic measurement of the smallest device that would normally be
installed in a rack. Servers are often described as "1U" or "2U" servers, which
simply means the unit height they consume when installed into a data centre
rack. So, a 42U rack can, in theory, house 42 1U servers, 21 2U servers, etc.
In reality, you'd probably want to also install other devices into the rack,
such as one or more network switches or power hardware; these devices may
each consume one or more units of space.

Our mini HPC cluster is stored in a 10U case. Therefore, if you can imagine 4
of these units stacked on top of each other, that gives you an idea of the size
of a single data-centre rack.
The image below shows an example of such racks in a data centre environment.

<img src="files/dc-racks.jpg" style="max-width: 60%" />

<small style="margin-left: 20%"><small>Photo by <a href="https://unsplash.com/@ismailenesayhan?utm_source=unsplash&amp;utm_medium=referral&amp;utm_content=creditCopyText">İsmail Enes Ayhan</a> on <a href="https://unsplash.com/photos/server-room-aisle-with-metal-equipment-racks-lVZjvw-u9V8?utm_source=unsplash&amp;utm_medium=referral&amp;utm_content=creditCopyText">Unsplash</a></small></small>

#### Compute / interactive / storage nodes

The mini HPC cluster consists of a total of 36 nodes. Each of these nodes is
a "Raspberry Pi 5" computer - a small, low-cost, low-power "single board" computer.
The Raspbery Pi was first launched in 2012 as very low-cost, simple, small, computer that aimed to help make computing and computing skills more accessible and to raise levels of basic computing knowledge.
Several iterations have followed, generating widespread interest for a large range of computing use cases. The latest Raspberry Pi at the time of writing, the Raspberry Pi 5, is still relatively low-cost and follows the same design as the original Pi.
However, it is quite a powerful device capable of running a range of operating systems and software and
comfortably undertaking modest computing tasks.
It can be used as the basis for a low cost desktop PC with the addition of a monitor, keyboard and mouse. Over the years, a range of different additional Rapsberry Pi devices of different sizes and with different connectivity options have been launched.

A single Raspberry Pi 5 board from our cluster is shown in the "_Anatomy of our mini HPC cluster_" image.

Of our 36 nodes, 32 are dedicated compute nodes, that
means that they are focused on undertaking processing for tasks submitted to
the cluster by users. Users don't generally interact with (or have access to)
these compute nodes themselves.

One node is our interactive or login node (also sometimes called the "head
node"). This is the computer that end users of the cluster can log in to if
they want to run tasks on the cluster. Users set up and run their task (known
as a job) via this node. They submit this job to a "job scheduler". This job
scheduler handles the process of running the user's job on one or more of the
thirty-two compute nodes. (more on job schedulers in a little while)

Finally, the remaining three cluster nodes form a small storage "array". Each
of these nodes has a disk attached to it and the three nodes with their
corresponding three disks work together to provide a pool of disk storage place
for cluster jobs and related user data.

Note that Raspberry Pi nodes are, physically, very small and so putting a
single Raspberry Pi node into a 1U high slot in a rack and consuming the full
19-inch width of this slot is a very inefficient use of space. In a real data
centre environemnt, it's likely that each 1U or 2U block of space in a rack
will be taken up by a single server (which may potentially have multiple CPUs,
GPUs and disks within it). In the case of our system, we use special 1U
Raspberry Pi rack mount units that each take 4 Raspberry Pi nodes. As a result,
each 1U "slot" in our rack case houses 4 Raspberry Pi nodes.

#### Storage

A key aspect of the cluster design is that our compute nodes do not have any
onboard disk storage. The version of the Raspberry Pi that we are using has 8GB
of onboard memory - that's working memory for running the operating system and
applications that you run. This RAM (Random Access Memory) is different to
persistent disk storage in that it is what is called volatile memory - when you
turn of the node, all data in this memory is lost! Raspberry Pis therefore
need either an SD memory card to be placed into their memory card slot, or to
have some form of disk storage attached via one the various expansion ports
that are provided. An alternative option is that the network connection to the
computer can be used to load an operating system and other required software
into memory when the computer is powered on. This last option is what is used
for our compute nodes in our cluster.

For our interactive node, a 2TB, high-speed, NVMe solid state disk is attached
and has the Raspberry Pi "Raspbian" Linux operating system installed.

Our small, 3-node, storage array is not currently actively in use on the cluster but
this has the capability to provide an additional 8TB of high-speed storage if required.

With the current set up, the user storage on the login node is made available
to compute nodes across the network using a system called NFS (Network File
System). This ensures that when a user has something in their home folder on
the login node, that data is also accessible to any of the compute nodes.
Compute nodes will need access to this data if they are running a job on behalf
of the user.

#### Network switch

At the core of the cluster is a data-centre-grade network switch. This switch
fills a 1U high "slot" in our case. It provides 48 network ports which allows
up to 48 compute nodes to be connected. It also provides additional "uplink"
ports which would be used in a data centre environemnt to connect the switch to
the rest of the network.

Our switch is representative of the sort of switch that would be used in
large-scale data centre environments, including HPC clusters or other servers.
In a data centre, where many of these switches are likely to be deployed to
connect large numbers of computers together, administrators make use of the
remote management functionality of such switches which lets network
administrators configure and manage a switch and identify faults or investigate
error messages remotely.

Standard network "patch cables" are used to link each Raspberry Pi node to the
switch. The cables carry data from the node to the switch enabling all the
nodes to communicate with each other.

Another important feature of our switch, which is less likely to be used with a
regular HPC cluster, is "Power-over-Ethernet" (PoE). This is a network
specification that allows a switch with PoE support to provide not just data to
devices that are connected via network patch cables, but also to provide power
to devices over the same cable. Raspberry Pis offer support for
Power-over-Ethernet with the addition of an extra PoE board connected to the
Raspberry Pi. This means that we can also power our Raspberry Pis from the
switch too. This saves having to run a separate power cable to each Rasbperry
Pi and to have a power distribution board that can provide power to 36 separate
nodes!

In a real cluster, the amount of power that a network switch can offer via PoE
is nowhere near enough to power a real server and so each node in the cluster
will have both separate network and mains power connections.

#### Power Distribution Unit

Also in our mini HPC cluster case is a "Power Distribution Unit" or PDU. This
device is similar to the multiway extension plugs you may use at your home or
office to connect multiple devices to a single mains socket. However, in the
case of a data centre rack, PDUs are designed to fit in the standard 19-inch
rack format. Our PDU is a 1U height unit. It has an incoming mains power
connection and then 8 outputs (using special "IEC" mains connectors rather than
standard plugs) into which devices can be connected. Our switch has two power
supplies, each with a separate mains input so we connect both these connections
to our PDU. In a real-world cluster deployment, redundancy is important so both
connections into a dual power-supply switch or compute node will normally be
connected to separate mains connections on different circuits such that if one
fails, the unit is still receiving one active power input.

#### Cooling

The final item we'll consider here is cooling. Computers, especially
high-performance servers, generate _a lot_ of heat. This heat has to be removed
from the casing and rack. Our system is air-cooled system meaning it relies on
fans to remove heat that has been channelled away from the computer chips on
the nodes using heatsinks. Modern large-scale data centre deployments are now
increasingly moving to water cooled setups where water is pumped round a system
of pipes that connect to the various heatsinks within a computer system,
removing the heat. Hot water then passes through a heat exchanger to remove the
heat from the water so it can pass round the system again (this is known as a
closed-loop cooling system - there are other types of liquid cooling system
that may be used).

Data centres, particularly those hosting air-cooled systems tend to be very
noisy, partly as a result of all the fans running on the computer systems to
remove heat.

In our cluster, each node has a small cooling fan on the node itself, and then
a large 3U unit at the rear of the case housing three powerful fans helps to
suck cooler, ambient air from the room through the casing and the compute nodes
to remove hot air from the casing.

<!--
explain PoE HATs/CPU/RAM and perhaps how the power distribution unit fits in
-->

## System software

The aspects of the cluster detailed so far are all hardware. However, as with
all computer systems, the software that runs on this hardware represents a very
important part of providing a usable system!

Our cluster runs Linux. Linux is a community-developed and maintained open
source operating system. There are many different "flavours" or distributions
of Linux. These include commercial, paid-for, variants that offer things like
support and other benefits that are designed for enterprise customers. However,
a large number of Linux distributions are freely available. The default Linux
distribution for the Raspberry Pi is their own "Raspbian" distribution which is
based on the widely used, free, Debian Linux. We run Raspbian as the main
operating system on our cluster nodes.

As highlighted above, a very important piece of software when working on an HPC
cluster is the _job scheduler_.

A job scheduler is essential because a cluster is generally a shared resource
that has a finite set of hardware and the demand on this hardware can be
substantial with multiple users often wanting to run jobs concurrently. HPC
clusters are also, by nature, servicing users who want to do large scale
computations and in some cases, such computations may run for hours, days or
even weeks. Users won't know exactly when resources are available so they can
submit their job to a queue and the job scheduler manages the process of
running jobs on the available resources as soon as the required resources are
available.

When submitting a job to a cluster, users have to specify what resources (e.g.
system memory (RAM) required, how many nodes and CPUs or GPUs) they require and
how long they expect their job to take.

The scheduler uses this information to prioritise jobs and make the most
possible use of the available resources.

There are a number of different schedulers but one of the most commonly used
job schedulers within the research community is
"[Slurm](https://slurm.schedmd.com)" (Simple Linux Utility for Resource
Management). 

There will be more information on Slurm in the following episode.

<!-- add more information on filesystems and memory -->

## Different types of HPC workload

<!--material on HPC types: https://www.hpc-carpentry.org/hpc-python/06-parallel/index.html, https://train.rse.ox.ac.uk/material/HPCu/high_performance_computing/hpc_parallel_intro/01_introduction .....  looks like the HPC Carpentry link doesn't work, maybe this is now the correct one? https://hpc-carpentry.github.io/hpc-intro/17-parallel.html -->

We've talked about the different hardware components of an HPC cluster that
determine the system's computing power, system memory, disk storage and network
bandwidth.
These can be configured and used in a variety of different ways to suit the
type of problem at hand. For example, some problems may require a lot of storage
space but limited CPU power, while others may require the opposite.

### Parallel computing

A key aspect of a High-Performance Computing cluster is that it is formed of
lots of computers (or nodes). There is a limit to the amount of computing power
available in a single CPU, and while large servers may have 2 or even 4 CPUs
within them, this still means that there's a limit to how much computing power
a single node can can offer. That means that if we want to use more computing
power than a single node can provide, we need need multiple nodes.

::::::::::::::::::::::::::::::::::::: callout

### The shift to multi-core CPUs

If we go back 20-25 years, Central Processing Units (CPUs) in computers almost
all had one "core". Moore's Law, named after Gordon Moore, a co-founder of Intel
back in the 1960s, suggested that the number of transistors that would fit on a
chip would double every couple of years. This increase in transistors would
provide more capacity for computational capabilities but computers still
ultimately had a single central processing core that could handle one thread of
instructions at any point in time.

This growth in the number of transistors allowed for more advanced chips but
chips are also governed by a "clock", an oscillating electrical signal that
triggers internal operation of the CPU, causing it to run instructions.
The ability to put more transistors on a chip was a result of these transistors
getting smaller and this reduction in size also meant transistors consumed less
power. This reduction in power usage for a given number of transistors
contributed to them being able to operate at higher clock frequencies, ultimately meaning that they could
do more in a given period of time. While the very earliest CPUs had clock
frequencies in the hundreds of kHz (hundreds of thousands of cycles per second),
which already sounds very impressive, by the early 2000s, CPUs were operating
with clocks in the GHz, billions of cycles per second!

Increases in clock speed cannot continue indefinitely due to a range of
increasingly complex technical challenge. As a result, clock speeds began to
plateau in the mid 2000s. To enable more computing power to be squeezed onto a
chip, designers began to include more CPU "cores" on a single chip, meaning
that a separate set of instructions could be run at the same time by each core
on the chip.

Software that was always built on the basis of a single thread of instructions
being run at once couldn't necessarily benefit straight away from this change
(unlike increases in clock speed which generally enabled any existing software
to run more quickly straight away since a single CPU core could simply process more
instructions in a given time period). However, as software began to be written
to take advantage of the fact that there may be the ability to undertake
multiple tasks at once, the availability of multiple cores began to demonstrate
huge benefits. In 2026, the largest server CPUs now have 64 or even 96 cores
within a single CPU chip. These large core counts offer the potential for a
huge amount of computation to be undertaken at once, but software needs to be
designed and written to take advantage of this.

::::::::::::::::::::::::::::::::::::::::::::::::

We can see from the above callout box that a single CPU in a modern
high-performance server can undertake a lot of computation in its own right. However,
computational work to investigate research challenges can use extremely large
amounts of computing power. Consider running large-scale simulations, modelling
digital twins, searching or analysing very large quantities of data or, of
course, AI training and inference - these
are a few examples of the many areas where large quantities of computing power
can be consumed and clusters are often used. In these cases, the requirement
for computing goes beyond what a single node can offer and the computation
needs to be spread across multiple nodes. This is not automatic and requires
highly-skilled software engineers (generally specialist Research Software
Engineers) to understand the problem being undertaken and write code that can
take advantage of the computational capabilities offered by multiple computing
nodes.

There are two key types of parallel computation that we highlight below. The
design of a cluster and the hardware it uses can affect how capable it is of
handling these types of problems.

### Embarrassingly parallel computational problems

Some scientific problems require either running the same task multiple times,
but with different parameters, or running the same process across each item
in a large set of data.

The key point here is that the same piece of work is being done multiple times
but with a different piece of data each time. When undertaking the task on any
piece of input data, this task completely independent from that same task being
carried out on another piece of data.

Consider a (very large) stack of 10,000 pieces of paper. Each has a
mathematical calculation written on it. A single person is asked to work through the
stack of paper, undertaking each calculation and writing the result on a very
large whiteboard! This is going to take some time. However, if we find another
9 people, who can all undertake the calculations at exactly the same speed as
the first person, all 10 people can sit in a line, taking 1 sheet at a time off
the stack of paper, undertaking the calculation and then writing the result on
the whiteboard. We can assume that the calculations will be completed 10 times
quicker. If we could find a total of 1,000 people willing to sit in a large
room and each work through the stack of paper carrying out calculations and
writing the result on the whiteboard, each person would only have to undertake
10 calculations and we could, in theory complete the calculations 1,000 times
quicker than a single person doing this.

This is an example of an "embarrassingly parallel" problem and it actually
works as quite a nice analogy for a High Performance Computing system. In this
example, each person is the equivalent of a computer node (or in fact, one core
within a CPU in one computer node, but this a nuance we won't go into here).
Our stack of papers represents an input data file and our large whiteboard
represents some for of shared disk storage or shared database that all compute
nodes have access to.

In fact, if we were going to undertake this task on a multi-node HPC system,
we'd take our input data (our stack of 10,000 sheets of paper) and we'd look at
how many compute nodes we wanted to use to run the task (how many people are
available to undertake the calculations). Rather than getting the people to get
up to take another sheet off the main stack of paper somewhere in the middle of
the room, we'd probably actually split our large stack into a set of
evenly-sized sub-stacks based on the number of people available to do the
calculations and we'd give each person one of these stacks right in front of
them, saving them having to get up and walk across the room to the main stack
after each calculation! Similarly, when running an HPC task, we would probably
"partition" our input data into evenly sized blocks and pass one to each
compute node that is going to undertake the computation.

The people calculating the results might write the results to their set of
calculations on a piece of paper in front of them and then all these pieces of
paper are collected by someone going round the room when everyone has finished,
combining these results together into a single list on the whiteboard.
Likewise, for our HPC job, results may be stored locally on the computer
undertaking the computation and then sent back to a master node along with all
the other results at the end, or they may be sent directly to some form of
shared storage or database, akin to walking across the room to write the result
on a large shared whiteboard!

This, while a very simplified example the avoids some of the complexities of
real-world parallel computation, provides an example of an "embarrassingly
parallel" task.

This example also provides an example of a concept that is often called
*High-Throughput Computing* (HTC), which not only runs multiple independent
jobs in parallel, but does so, in general, on multiple standard computer
systems that don't necessarily need to have any specialised hardware in them
(although they may have much larger CPUs and more memory and storage than your
everyday laptop or desktop to enable them to do more computation).

For large embarrassingly parallel tasks, the priority is having a large number
of CPUs (or GPUs), with the way that computers are connected to each other
being less important - this will normally be via a standard wired Ethernet
connection, very similar to the wired network ports you may have on your home
Internet router.

Indeed, large-scale high-throughput or embarrassingly parallel computations can
be carried in a wide range of computing environments, not just clusters. A
great example of this was the [SETI@home](https://setiathome.berkeley.edu) (Search for Extraterrestrial Intelligence)
project, a scientific project that enabled people to use their own computers to
process radio telescope data as part of the search for intelligent life beyond
Earth! The computers of registered SETI project supporters would have packets
of data sent to their computers for processing and the results would then be
sent back to SETI's servers.

<!--
### Shared memory parallelism

A different kind of scientific question might rely on the analysis of very large datasets.
Here, CPUs are able to work on tasks independently, but they all need access to the same dataset.

For this kind of tasks, all CPUs need to be part of the same node and have access to the same RAM.
-->

### Tightly-coupled parallelism

Sometimes, computational tasks can be parallelised by splitting them up into
different blocks that are sent to different computers, but there are
still dependencies between the blocks of the computation. In such cases the task
can't simply be split up into completely independent tasks that are sent off to
different computers where they are run completely independently of each other. The
different parts of the computation need to exchange information - they are
tightly-coupled to each other.

Great examples of problems that involve this sort of parallelism are things
like Computational Fluid Dynamics or Finite Element Analysis problems. Think
about undertaking a simulation of fluid flowing down a channel with an
obstruction in the middle. We might want to apply the Navier-Stokes equations
to model this flow. This would normally involve splitting the space that we're
modelling into a set of blocks (a mesh of cells). As part of solving the
equations across this space, each cell needs to exchange data with its
adjoining cells. In a parallel computing environment, in the same way we split
up our computation across multiple nodes in the embarrassingly parallel
example, we'd probably want to do the same for our mesh in this case. However,
our cells will end up spread across different physical computer nodes and there
will therefore be cases where one or more of a given cell's neighbours are
being processed by a different physical computer. In this case, data can be
exchanged between computers via a network connection, which all computers in
the cluster will have anyway.

However, within a single computer, the connection between a CPU and the
computer's memory is exceptionally fast and can transfer large quantities of
data in a fraction of a second (this is a bit of a simplification since there
are multiple layers of memory in a modern computer including the system memory
and different "cache" layers that are much smaller but also much faster to
access, nonetheless, the basic principle stands for this explanation). Standard
network connections between compute nodes are, comparatively, slow for
transferring data.

To address this, clusters that are designed specifically to be efficient for
solving tightly-coupled parallel problems will generally have specialist
"low-latency" networking hardware linking the nodes to each other. Not only
does this allow for data to be transferred between nodes at a higher bandwidth
than standard networking, it also uses different "protocols" that significantly
reduce the time it takes for a transfer of data between nodes to be initiated
and processed, further reducing the time required for these important exchanges
of data between nodes.

<!--

CPUs (flexible, resource-intensive) versus accelerators (do something repetitive very efficiently). e.g. for ML you need linear algebra where you need to do a lot of the same kind of calculation. These are simpler in some way because they are able to do fewer things but they are very efficient at doing the thing it was created to do.
    flexibility vs speed
-->


::::::::::::::::::::::::::::::::::::: challenge 

## Parallelisation scenarios

For each of the following cases, consider how independent the constituent tasks are:

- Number addition
- Search in a database
- Modelling the flow of air over an aircraft wing

:::::::::::::::::::::::: solution 

## Solution
 
- Completely independent, as numbers can be added in any order and the outcome is the same
- Fairly independent, but dependent on goal. If the goal is just finding a keyword, a database can be split into multiple chunks that can be searched independently.
- This is an example of a tightly-coupled fluid dynamics problem - the space being modelled can
  be split into separate blocks but the equations required to model the airflow
  will require extensive sharing of data between the blocks or cells.

:::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::

## Visible HPC

A lot of the things we have been discussing can feel a bit abstract.

What does a node look like?
Where is a process happening?
How do these computers communicate with each other?
What actually happens when a node undertakes a computation?

In the past, many universities hosted their own data centres containing
large-scale computing equipment on-site. It was not uncommon for people to
sometimes be able to visit these facilities as part of an open day or campus
visit. This opportunity gives people a real feel for the scale of large
computing infrastructure - the heat it generates, the noise produced by fans,
cooling systems, etc.

Below you can see a picture from a Data Centre hosting Imperial's High-Performance Computing resources.

<!--

Photographer
Dave Guttridge

-->

![Imperial's HPC facilities.](files/230620_DG_ICL_Slough_Data-057.jpg){alt='Image of two people standing next to large servers.'}

<!--

Importance of visible HPC - the importance of the thing being there
this is representative of the real world
-->

For better or worse, it is now increasingly rare for researchers and people in
research-supporting roles to have the opportunity to visit such facilities and
get first-hand experience of what this equipment looks like.

That's where mini HPC clusters like ours come in!
While the resources are much smaller and more simplistic in the way they are
deployed, they provide an opportunity for a wider audience to get first
experience of what this kind of infrastructure looks like, how it operates and
how to interact with it.

Here is a picture of our own mini HPC cluster.

![Mini cluster!](files/mini-cluster.jpg){alt='Image of a little cluster.'}

Clearly, this is a very different beast to the resources shown in the data
centre picture above!

Our cluster is much smaller and, at least somewhat, portable.
However, the design of our cluster is realistic and can help build a visual connection to the real thing.

Let's look at how:

- the rack is 19 inches in width, which is the industry standard
- at only 12U, our cluster is rather short but stack four of them and you get a typical full size rack (42-48U)!

If we take a closer look at Imperial's HPC facilities, we again see nodes connected by cables!

![Detail of Imperial's HPC facilities.](files/230620_DG_ICL_Slough_Data-211.jpg){alt='Image of a close up of the cluster nodes.'}

This is all about how our cluster _looks_, but let's now talk about what is inside it.

As highlighted above, the workhorse of our cluster is made up of 36 Raspberry
Pi 5 computers. Thirty-two of them are used as compute nodes, one as the
interactive login node and three as a distributed storage system. 

Raspberry Pi computers are a convenient choice for this mini cluster because
they are easily available, relatively inexpensive and have a suite of
compatible hardware and software, due to their popularity. They are also
efficient and consume very limited power compared to real HPC nodes.

Since our cluster nodes are interconnected with standard Ethernet networking,
our system is more representative of High-Throughput Computing HPC
infrastructure. In reality, deploying specialist low-latency, high performance
networking infrastructure with small, low-powered Raspberry Pi nodes is not
practical since suitable hardware does not exist.

Nonetheless, our network switch is an enterprise-grade device and very similar
to what you might see used for standard Ethernet networking in a real data centre.

::::::::::::::::::::::::::::::::::::: keypoints 

- HPC clusters typically consist of a set of nodes, used for user login,
  computation and storage, and network interconnects.
- Different types of research questions may be best tackled by different types
  of HPC infrstructure. This depends on how interdependent the calculations
  being undertaken are and how much data there is.

::::::::::::::::::::::::::::::::::::::::::::::::

