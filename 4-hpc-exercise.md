---
title: "Exercise: Running a simple HPC job"
teaching: 0
exercises: 30
---

:::::::::::::::::::::::::::::::::::::: questions 

- How do I get some code onto a cluster and build it?
- How do I run an example job?

::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: objectives

- Run an actual cluster job via a batch scheduler.

::::::::::::::::::::::::::::::::::::::::::::::::


## HPC Excercise: Computing the Mandelbrot set

Now let's return to our work with the cluster and get to grips with running a
simple job.

We're going to calculate and plot the Mandelbrot set.

:::::::::::::::::::::::::::::::::::::: callout

### Calculating the Mandelbrot set (in parallel!)

The code we're going to run is a simplistic parallel implementation of the Mandelbrot
calculation. It takes the space over which the calculation is going to be
carried out and splits it into horizontal "slices", based on the number of
processors requested for the computation.

Each of these slices is distributed to a separate processor core in the cluster
using the Message Passing Interface.

Once each CPU has done its computation, the results are sent back to the core
elected as the main core of the set, where the pieces are combined and a final
output image is generated.

This code is somewhat inefficient since it iteratively calculates a small bit
of each slice at a time, before sending that back to the main core. This
introduces more communication between the nodes than is necessary but it is
useful as a demonstration of how parallel computations are undertaken.

::::::::::::::::::::::::::::::::::::::::::::::

#### 1. Get the code

Download the single C file containing the code and save it to your Downloads folder.

[Download the example code](https://drive.google.com/uc?export=download&id=1fXQg1STKZBDAaUf-9sDcPoDggPbEnM6m)


#### 2. Upload the code to your user account on the cluster

Here we're going to use the approach we looked at in the previous episode to copy this code
to the cluster using Secure Copy (`scp`).

Reopen or switch to your terminal window that you opened previously. Use the
`cd` command to change to the Downloads directory (where you just downloaded
the file to).

On a Mac, your `Downloads` directory is likely to be `/Users/<your username>/Downloads`, on 
Windows, the standard path will be the same but if you're using the Windows
Command Prompt, then you'll probably need to replace the forward slash (`/`)
separators with backslash (`\`). You should end up with commands similar to the following.

(_Note that in our terminal examples, we use `$` to represent the
terminal prompt, you won't actually type the dollar sign, this just denotes
that you're entering a command into the terminal.)

```bash
$ cd /Users/<my username>/Downloads

$ scp ./mandelbrot-mpi-slurm.c guestXXXXX@cluster.name:mandelbrot-mpi-slurm.c
password:
mandelbrot-mpi-slurm.c                                            100% 6684   425.5KB/s   00:00
```

#### 3. Log in to the cluster and build the code executable so we can run it

As we tried in the previous section, open a remote Secure Shell session on the
cluster using the SSH command:

```bash
$ ssh guestXXXXX@cluster.name

guestXXXXX@vhpc-main:~ $
```

Now we'll create a folder in which to work, move the code there and "compile"
the code. This will generate an executable program file that the cluster can
run from the raw C programming code that we uploaded.

```bash
$ ls
mandelbrot-mpi-slurm.c

$ mkdir mandelbrot
$ mv mandelbrot-mpi-slurm.c mandelbrot/
$ cd mandelbrot
$ pwd
/home/guestXXXXX/mandelbrot
$ ls
mandelbrot-mpi-slurm.c
```

Now we're going to use a special version of the C compiler that's installed on
the cluster that is specificially designed for compiling parallel programs that
use Message Passing Interface:

```bash
$ mpicc mandelbrot-mpi-slurm.c -o mandelbrot-mpi-slurm
$ ls
mandelbrot-mpi-slurm  mandelbrot-mpi-slurm.c
```

`mandelbrot-mpi-slurm` is our executable file that the cluster will run.


#### 4. Create our job submission script

Before we can run our cluster job, we need to create a job script that will tell the cluster
what resources we need to run the job and what executable file it should run.

We're going to use a very simple text editor called `nano` to create this file.

Run `nano mandelbrot.slurm` at your terminal to open a new text file named
`manderbrot.slurm` for editing.

Into this file we're going to add the following content:

```
#!/bin/bash
#SBATCH --job-name=mandelbrot-guestXXXXX
#SBATCH --nodes=8
#SBATCH --ntasks-per-node=2
#SBATCH --time=00:05:00
#SBATCH --output=mandelbrot_guestXXXXX_%j.out

# Use mpirun to launch the code across all 8 allocated cores
mpirun ./mandelbrot-mpi-slurm
```

To save this file and exit `nano`, hold down the Ctrl (or 'control') key and
press x. You'll then be asked if you want to "save modified buffers'. Press y
to say that we want to save. You'll then be asked to confirm the file name.
This should be the file name we already specified so you can just press Enter.

Let's now take a quick look at this job script. The `#SBATCH` items at the top
are key. They are directives that the Slurm job scheduler will read. 

`#SBATCH --job-name=mandelbrot-guestXXXXX`

Here we're assigning the job a name, this is important so you know which job is yours if
you look at a long list of running or queued jobs.

`#SBATCH --nodes=8`

Next we're saying how many nodes we want the job to run across, in this case 8.
Note that this is not the number of cores (in the case of our cluster, each
node has 4 cores). This is the number of actual Raspberry Pi nodes that our job
will run on.

`#SBATCH --ntasks-per-node=2`

This is the bit where we say how many "tasks" we want to run on each node, in
the case of this code, this will map directly to the number of cores we want to
use out of the 4 on each Raspberry Pi node.

`#SBATCH --time=00:05:00`

This says how long we expect the job to take to run. In reality it'll take
around 25 seconds, but we set the timer to 5 minutes. If the job were to run
for longer than this, Slurm will probably cancel it but this depends on local
policies and configuration.

`#SBATCH --output=mandelbrot_guestXXXXX_%j.out`

Finally we specify a file to put any output information into. This might be
text output generated by the program, or it might be error messages if
something were to fail with the code, for example. Note the `%j` towards the
end of the file name. When you submit a job to the cluster, it is assigned a
job ID. So that you can differentiate between the output from multiple runs of
the task, the file will have the `%j` replaced with the job number.

#### 5. Running our job

We'll first check we're in the right location and that we have all the
necessary files present.

```bash
$ ls
mandelbrot-mpi-slurm  mandelbrot-mpi-slurm.c  mandelbrot.slurm
```

We're also going to highlight some simple Slurm commands at this point:

 - `squeue` will show us the job queue and the status of our job(s)

 - `sbatch` is the command we'll use to submit a batch job.

 - `sinfo`, which may only be available to cluster administrators, shows the
   availability of nodes in the cluster.

```bash
$ sinfo
PARTITION AVAIL  TIMELIMIT  NODES  STATE NODELIST
normal*      up 1-00:00:00      4  down* vhpc[09-12]
normal*      up 1-00:00:00      8   idle vhpc[01-08]

$ squeue
    JOBID PARTITION     NAME     USER ST       TIME  NODES NODELIST(REASON)
```

Now let's run the job:

```bash
$ sbatch mandelbrot.slurm 
Submitted batch job 1123

$ squeue
     JOBID PARTITION     NAME     USER   ST      TIME  NODES NODELIST(REASON)
      1123    normal mandelbr guestXXXX  R       0:02      8 vhpc[01-08]

```

We can now wait for our job to complete and once it's done, we should see the
generated output file `mandelbrot.ppm` and the job output text file, in the
case of the above sample job, `mandelbrot_guestXXXXX_1123.out`.

```bash
$ ls
mandelbrot_guestXXXXX_1123.out  mandelbrot-mpi-slurm  mandelbrot-mpi-slurm.c  mandelbrot.ppm  mandelbrot.slurm

$ cat mandelbrot_guestXXXXX_1123.out
Rendered 5000x4000 fractal with 16 processes in 14.822876 seconds.
```

#### 6. Postprocessing and output file retrieval

Now we're going to do some quick postprocessing on our output which is in a
very simple image format "ppm". We'll convert it to JPG format so that it can
be viewed easily in any image viewing package on our own laptop or desktop.
We're going to use the very flexible image processing tool called "imagemagick"
and it's `convert` command-line tool.

```bash
$ convert mandelbrot.ppm mandelbrot.jpg

$ ls
mandelbrot_guestXXXXX_1123.out  mandelbrot.jpg  mandelbrot-mpi-slurm  mandelbrot-mpi-slurm.c  mandelbrot.ppm  mandelbrot.slurm
```

Now we can exit from the cluster using the `exit` command, copy the output file
`mandelbrot.jpg` back onto our local machine and see what we generated with our
cluster computation!

We're now going to use the `scp` command to 'pull' the output file back from
the cluster to our laptop or desktop and view it.

Back on the local terminal on your laptop, after exiting from the cluster:

```bash
$ cd /Users/<my username>/Downloads

$ scp guestXXXXX@cluster.name:mandelbrot/mandelbrot.jpg ./
password:
mandelbrot.jpg                     100% 1035KB   9.1MB/s   00:00
```

Now let's take a look at our output and see what we've computed!

This was an example of the full end-to-end process of setting up and running a
simple parallel job on an HPC-like cluster. In a real large-scale cluster,
there would be a number of further considerations, job scheduler options, and
more.

However, this exercise has been a realistic example and we hope this has given
you some idea of how HPC infrastructure works.