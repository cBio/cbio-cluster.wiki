### MSKCC cBio Cluster User Guide

## Overview
The cBio cluster consists of 30 Exxact dual-socket E5-2665 2.4GHz nodes (32 hyperthreads/node) with 256GB of memory.  Each node is configured with 4x NVIDIA GTX-680 [20 nodes] or 4x GTX-Titan [10 nodes] GPUs.

## System configuration

There are 30 compute nodes in the cluster, each containing
* 2x [Intel Xeon E5-2665 2.4GHz CPUs](http://ark.intel.com/products/64597/) in [hyperthreaded](http://en.wikipedia.org/wiki/Hyper-threading) mode, providing a total of 32 threads per node
* 256GB memory (16 x 16GB DDR3 1600MHz ECC/Reg server memory)
* 4x NVIDIA GPUs per node, either [4GB GTX-680s](http://www.geforce.com/hardware/desktop-gpus/geforce-gtx-680/specifications) [20 nodes] or [6GB GTX-Titans](http://www.geforce.com/hardware/desktop-gpus/geforce-gtx-titan/specifications) [10 nodes]
* 10GE ethernet interfaces [Intel E10G42BTDA Server Adapter X520-DA2 10Gbps PCIe 2.0 x8 2xSFP+ ports](http://ark.intel.com/products/39776/Intel-Ethernet-Converged-Network-Adapter-X520-DA2)] connected to a [Dell PowerConnect 8164F 10GE 48-port switch](http://www.dell.com/us/business/p/powerconnect-8100/pd) [
* 1GE ipKVM and IMPI2.0 compliant management interfaces connected to a [Dell PowerConnect 2848 1GE 48-port switch](http://www.dell.com/us/business/p/powerconnect-2800/pd)

The compute nodes are provided by [Exxact Corp](http://exxactcorp.com/).  See [this link](http://exxactcorp.com/index.php/solution/solu_detail/73) for an image of the node chassis.

## Storage subsystem

# Overview
Fast local filesystem storage for the cluster is provided by a [GPFS](http://www-03.ibm.com/systems/software/gpfs/) filesystem hosted on Dell servers.  This filesystem is intended for caching local datasets and production storage, rather than long-term data archival.  This storage is shared by all cBio groups, and quotas will be enforced after a friendly user period ends.

# Home directories

# Group shared directories

# Local node scratch space

# Architecture

## System access

# Obtaining access

# Logging in

# Passwords

Password-based login is not currently supported.  Login via activation of trusted ssh access is currently the only login method supported.

## Globally-installed software

# Installed software packages

# Modules

# Requesting installation of additional software

## Compiling code on the cluster

## Running jobs on the cluster

# Batch queue system overview
The batch queue system is still undergoing trials and tuning.  We currently use the [slurm](https://computing.llnl.gov/linux/slurm/) batch queue system (see below).

# Submitting jobs to the batch queue system

# Submitting GPU jobs to the batch queue system

Example:
```
#!/bin/tcsh
#  Batch script for MPI GPU job on the cbio cluster
#  utilizing 4 GPUs, with one thread/GPU
#
#SBATCH --job-name=jobname
#SBATCH --time=12:00:00
#SBATCH --partition=gpu
#SBATCH --nodes=1
#SBATCH --ntasks-per-node=4
#SBATCH --output=jobname-%j.stdout
#SBATCH --error=jobname-%j.stderr
#SBATCH --gres=gpu:4
```

# Monitoring batch jobs

# Interactive jobs

You can use `srun --pty -I --partition=active` to start interactive jobs.

Example: To start an interactive job with time limit of 1 hour, using up to 1GB of memory, requesting one GPU (GTX-Titan), and starting the `tcsh` shell: 
```
srun --pty -I --mem=1000M --partition=active --gres=gpu:1 --constraint=gtxtitan tcsh
```

If you're using the GitHub for Mac, simply sync your repository and you'll see the new branch.

### Designer Templates
We've crafted some handsome templates for you to use. Go ahead and continue to layouts to browse through them. You can easily go back to edit your page before publishing. After publishing your page, you can revisit the page generator and switch to another theme. Your Page content will be preserved if it remained markdown format.

### Rather Drive Stick?
If you prefer to not use the automatic generator, push a branch named `gh-pages` to your repository to create a page manually. In addition to supporting regular HTML content, GitHub Pages support Jekyll, a simple, blog aware static site generator written by our own Tom Preston-Werner. Jekyll makes it easy to create site-wide headers and footers without having to copy them across every page. It also offers intelligent blog support and other advanced templating features.

### Authors and Contributors
You can @mention a GitHub username to generate a link to their profile. The resulting `<a>` element will link to the contributor's GitHub Profile. For example: In 2007, Chris Wanstrath (@defunkt), PJ Hyett (@pjhyett), and Tom Preston-Werner (@mojombo) founded GitHub.

### Support or Contact
Having trouble with Pages? Check out the documentation at http://help.github.com/pages or contact support@github.com and we’ll help you sort it out.