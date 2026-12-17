---
title: "What does an HPC workflow look like?"
teaching: 30
exercises: 10
---

:::::::::::::::::::::::::::::::::::::: questions 

- What are the basic steps of an HPC workflow?
- How do workflows differ for different types of HPC?
- How can we access and run tasks on an HPC platform?

::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: objectives

- Understand the workflow for running a task on an HPC platform.
- Successfully connect to a remote cluster.
- Understand what a job scheduler is and why it's used.

::::::::::::::::::::::::::::::::::::::::::::::::

## Basic steps
Now that we have a basic understanding of the why and what of HPC, let's have a
look at how someone might use an HPC system. This is the part where you'll get
an opportunity for some hands-on work with our mini HPC system.

The basic steps of an HPC workflow are displayed in the diagram below. What do
we mean when we refer to an HPC workflow? We are referring to the process of
running some research code on an HPC platform. Unlike your laptop or desktop
where you may download a piece of software, click install and then wait while
the system installs the software so you can run it, HPC systems are quite
different. They don't, in general, offer any form of graphical interface and
tasks have to be submitted to a "job scheduler" to be run, so the process of
preparing and running a job is a little more invovled.

![Basic steps in an HPC workflow.](files/workflow-diagram.png)

### Finding a suitable HPC platform

Once a researcher has established that their project would benefit from using HPC, they need to find out what HPC resources are available to them through their institution. 

If you are a research facilitator, or someone in a role providing advice or
assistance to people who are potential HPC users, you are likely to be someone
who would help with this!

Researchers will generally have the option to access a local HPC facility,
managed by their institution, or a regional or national resource dedicated to
supporting research.

At the time of writing (late 2026), the UK is in a transition for national
High Performance Computing resources and service on the national supercomputing system,
[ARCHER2](https://www.archer2.ac.uk/){target="_blank"}, hosted by EPCC, has
[recently ended](https://www.archer2.ac.uk/news/2026/11/20/end-of-service.html).

As an alternative, a number of recently funded National Compute Resources are
now available. These include:
[Baskerville](https://www.baskerville.ac.uk/){target="_blank"}, [Cirrus](https://www.cirrus.ac.uk/){target="_blank"} and
[Zenith](https://docs.hpc.cam.ac.uk/hpc/user-guide/zenith-quickstart.html){target="_blank"}.

For large-scale AI-focused computation,
[Isambard-AI](https://www.bristol.ac.uk/research/centres/bristol-supercomputing/#isambard-ai){target="_blank"},
hosted by the Bristol Centre for Supercomputing is currently the UK's most
powerful supercomputer. At the time of its launch, in July 2025, it was the world's 11th most
powerful supercomputer!

The [HPC-UK website](https://www.hpc-uk.ac.uk/facilities/){target="_blank"}
provides a community-maintained list of large-scale UK HPC resources but note
that this is not always up-to-date. A list of what access different UK universities have to local and
regional HPC facilities can be found on
[Zenodo](https://doi.org/10.5281/zenodo.21977720){target="_blank"}.

HPC provision in the UK is part of a changing landscape, which will develop
over the coming years guided by the joint DSIT and UKRI policy paper on the [UK Compute
Roadmap](https://www.gov.uk/government/publications/uk-compute-roadmap/uk-compute-roadmap){target="_blank"}.

Once a researcher has identified a suitable HPC facility, they will need to
follow that facility's instructions on gaining access.

Also note that advanced HPC facilities
are very expensive to deploy and run and many of the largest resources have
quite strict usage requirements and guidelines that mean gaining access may
require preparing and submitting an application to use the resource.

### Accessing and using an HPC cluster

#### Registration / access

Most HPC platforms will require you to undertake some sort of registration
process. For most local platforms, and increasingly for national platforms, this
may result in access being granted using your standard institutional account
via some form of login gateway. For other platforms, a custom account may be
set up for you and you'll be given details of how to login.

Ultimately, you'll need:
 - an address - a domain name - for the main computer in
the cluster that users log in to - often known as the login, interactive or head
node. This will look like an Internet web address without the "https://"
prefix. For example, `ourhpc.myinstitution.ac.uk`

 - a username (possibly your standard institutional user name)

 - a password and possibly MFA setup such as a "keypair", Authenticator app
   setup for generating one-time codes, or a passkey

#### Logging in

HPC clusters are accessed _remotely_, meaning that the cluster that you are
connecting to is likely to be physically located somewhere different.

Instead, you use your own computer to access the cluster by establishing a
_secure connection_ from your laptop or desktop to the cluster so you can enter
commands.

Interaction with HPC systems typically happens through a command-line interface (CLI), such as the Windows Command Prompt or the macOS Terminal.
It is important that this connection is secure, so that any data, code, or
output sent to, or received from, the HPC cluster cannot be intercepted.

This is usually achieved by using the Secure Shell (SSH) protocol to open an
encrypted connection between your computer and the cluster.

Let's now try logging into our own mini cluster!

You'll need to open a command prompt or terminal (these terms are often used
interchangeably) - both a type of Command Line Interface (CLI).

For more information, please refer to the HPC Carpentry episode on [Connecting Securely to an HPC Cluster](https://hpc-carpentry.github.io/hpc-intro/11-connecting.html){target="_blank"}.

Open the CLI of your choice and type the following:

```bash
ssh <cluster hostname>
```

_Note that you'll need to replace `<cluster hostname>` with the name provided
by the course organisers since this will change depending on the network that
the cluster is connected to._

If this worked correctly, you should see a "_command prompt_" that looks
something like this:

```bash
guestXXXXX@vhpc-main:~ $
```

The cluster runs the Linux operating system and so this is a Linux shell. If
you've never worked with the command line before, take a look at this
[Command-line cheat sheet](https://ubuntu.com/os/docs/latest/reference/command-line/cli-cheatsheet/)
for some examples of the different commands you can type.

We are now in the dedicated login node that was mentioned in the previous
episode! Any commands that you type here are being run on the login node of the
cluster itself. For any key that you type on your keyboard while in this
window, a message is being sent across the SSH connection to the cluster to
tell it the key that you've pressed such that the relevant letter, number or
symbol is displayed on the screen!

We're now going to exit from the cluster terminal to take us back to a command
prompt on our local computer.

Type `exit` and press Enter to run the command. The command prompt should
change and the terminal window may clear, taking you back to a prompt on your
own local computer.


#### Transferring files

The login node is basically the entry point to the cluster - it is not where we
would want to store large data files or have the computation for our jobs
actually run. On a busy cluster, there may be tens or even hundreds of users connected to this
node at any point in time. It can't handle all these users preparing their
computations to run while also having enough resource to actually run
computations itself!

As was mentioned in the previous episode, three of the nodes of our mini
cluster act as a dedicated storage system.
That is where we would normally be storing our files, like data and code.

It is possible to transfer individual files or entire directories to the cluster.
The simplest way to do so is the `scp` command, which stands for "secure copy".
`scp` copies files using the SSH "protocol". This means that the same secure
connection used to give you a command prompt on the remote cluster where you
can run commands is also used to securely send files to the cluster.

A more advanced option is `rsync` which provides more options than `scp` and is
specifically intended for synchronising the contents of large numbers of files,
identifying where files have changed on the remote system and only copying
files from one computer to another that have changed since the last time they
were copied.

For more information, please refer to the "Transferring Files with Remote Computers" episode, specifically from the section [Transferring Single Files and Folders with scp](https://hpc-carpentry.github.io/hpc-intro/16-transferring-files.html#transferring-single-files-and-folders-with-scp){target="_blank"} onwards.

We'll look more at the `scp` command shortly but the general structure of the
command is as follows:

```bash
scp <local_file> user@cluster.name:remote_destination   # to transfer a local file to a remote cluster

scp user@cluster.name:/path/to/file/on/cluster ./   # to transfer remote file on the cluster to the current location on the local system
```

:::::::::::::::::::::::::::::::::::::: callout

### Why do we want to copy files to/from the cluster?

A large cluster may have lots of specialist research codes pre-installed on it.
However, researchers frequently write their own code that they want to run on a
High-Performance Computing platform.

Today, researchers will normally have their code stored in some sort of
cloud-based code repository and there will be options to pull that code onto
the cluster from directly in the terminal window once connected to the cluster.

However, it's still common to want to copy your code from your local computer
to a cluster. It's also very common to want to copy files back from the cluster
to your computer that contain results, after a computation has completed.

For this reason, it's useful to understand how to copy files to and from a
remote cluster.

::::::::::::::::::::::::::::::::::::::::::::::

<!-- would this be a good place to talk about back-ups?-->

#### Schedulers
<!--
[what is SLURM, what are other schedulers]

batch versus interactive
-->
Before we go on to do anything more with the cluster itself, it's time to
introduce the concept of a job scheduler. 

On your desktop or laptop computer, you're the only user. You might be running
several apps at the same time (maybe writing a document, while emails are
arriving in the background, while you're also listening to some music!).
Despite all these things happening at once, none of them, in their own right,
are especially taxing for a modern computer so your computers processer is
rapidly switching back and forth between different tasks to keep everything
running, and probably it still has some spare capacity too!

HPC clusters are designed to handle computationally-intensive or data-intensive
tasks. These tasks are designed to take advantage of as much resource as they
have available to them - this is, after all the reason for using HPC in the
first place!

However, for this reason, what runs on each HPC cluster node needs to be
carefully managed. If you have a task that will consume all of the CPU power of
8 cluster nodes for 10 hours, nothing else can be allowed to run on those nodes
at that same time or they'll become overloaded and ultimately the node will
probably grind to a halt or a error will occur causing tasks to fail.

To deal with this, HPC clusters have traditionally been managed by a "batch
scheduler" or "job scheduler". These are programs that run on the cluster, keeping an inventory
of all the cluster's nodes and their capacity in terms of a number of CPU cores,
memory, etc.

When a user wants to run a job, they prepare a _**job script**_ which tells the
job scheduler not just what to run, but also provides a set of information on
the capacity requirements of the job - how many CPU cores/nodes it needs and how much
memory. The scheduler is then responsible for putting the job into a queue and
identifying when sufficient resources are available and which nodes the job 
should be run on. Once resources are available, the scheduler initiates the
running of the job.

Commonly used job schedulers for HPC clusters include:

 - [Slurm Workload Manager](https://slurm.schedmd.com/overview.html)

 - [PBS Professional](https://www.siemens.com/en-gb/products/hpcworks/pbs-professional/)
 
 - [IBM Spectrum LSF Session Scheduler](https://www.ibm.com/docs/en/spectrum-lsf/10.1.0?topic=lsf-session-scheduler)

<!--
Call-outs to consider including

- TREs
- data security
- software licensing (including per-core licensing)
-->

:::::::::::::::::::::::::::::::::::::: callout

### Additional topics for discussion

High Performance Computing is a large and complex field and there are many more
areas that we could go into but don't have time to discuss in the context of
this short course. Nonetheless, we flag a few areas here that you might want to
investigate if they're relevant to your work.

**Data Security:** If you're working in a field that involves sensitive or
personal data, there are many things you'll need to think about when working on
remote platforms. This is an advanced topic and there should be staff at your
university who can offer advice on this topic. It's very dependent on the
specific type(s) of data you're working with and the analysis you're intending
to undertake.

As an aside, there is a more fundamental aspect of data security - ensuring you
don't lose critical data that may have taken a significant amount of time to
collect or compute! You should ensure you understand the types of storage on
the platform you're using and how it works. Many HPC platforms will provide
high performance "scratch" or temporary storage space that is used for storage
of data from running jobs. Once a job completes, you may need to move your data
from that location to a more permanent location or it may be deleted
automatically after a short period of time.

**Trusted Research Environments (TREs):** Another area relating to secure and
sensitive data - TREs are special computing environments designed for working
with data that has to be kept highly secure, often on very specific platforms,
and can't be transferred elsewhere. A TRE will generally provide you with
access to some sort of remote computing environment in which you can undertake
your computations and this environment may be linked to or hosted on HPC
infrastructure ensuring that you have access to large-scale computing power. 

**Software licensing:** Much research HPC computation take place using open
source software. However, there are cases where commercial applications need to
be run. These can present a number of complexities. One of these is licensing.
Very specialist commercial software will be licensed in different ways but it
is often not tied to one specific user since this would be impractical on a
large shared computing platform. One approach that is used widely is per-core
licensing. The software licence will allow the software to be run on a maximum
of a given number of computing cores. In this case, a scheduler may also need
to manage this aspect of jobs too, in order to ensure that sufficient
core-licenses are available for a user to run their requested job.

**Further reading:** These are just some of the many advanced areas that
relate to HPC and we encourage you to search for online resources and local
institutional resources for any of these areas (and more) that may be of
interest to you or may relate to the use of HPC by potential users that you may
be supporting.

::::::::::::::::::::::::::::::::::::::::::::::