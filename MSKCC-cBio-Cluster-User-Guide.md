# Overview

The cBio cluster consists of 30 Exxact dual-socket E5-2665 2.4GHz nodes (32 hyperthreads/node) with 256GB of memory.  Each node is configured with 4x NVIDIA GTX-680 [20 nodes] or 4x GTX-Titan [10 nodes] GPUs.

## System configuration

There are 30 compute nodes in the cluster, each containing
* 2x [Intel Xeon E5-2665 2.4GHz CPUs](http://ark.intel.com/products/64597/) in [hyperthreaded](http://en.wikipedia.org/wiki/Hyper-threading) mode, providing a total of 32 threads per node
* 256GB memory (16 x 16GB DDR3 1600MHz ECC/Reg server memory)
* 4x NVIDIA GPUs per node, either [4GB GTX-680s](http://www.geforce.com/hardware/desktop-gpus/geforce-gtx-680/specifications) [20 nodes] or [6GB GTX-Titans](http://www.geforce.com/hardware/desktop-gpus/geforce-gtx-titan/specifications) [10 nodes]
* 10GE ethernet interfaces [[Intel E10G42BTDA Server Adapter X520-DA2 10Gbps PCIe 2.0 x8 2xSFP+ ports](http://ark.intel.com/products/39776/Intel-Ethernet-Converged-Network-Adapter-X520-DA2)] connected to a [Dell PowerConnect 8164F 10GE 48-port switch](http://www.dell.com/us/business/p/powerconnect-8100/pd) 
* 1GE ipKVM and IMPI2.0 compliant management interfaces connected to a [Dell PowerConnect 2848 1GE 48-port switch](http://www.dell.com/us/business/p/powerconnect-2800/pd)

The compute nodes are provided by [Exxact Corp](http://exxactcorp.com/).  See [this link](http://exxactcorp.com/index.php/solution/solu_detail/73) for an image of the node chassis.

## Storage subsystem

### Storage overview
Fast local filesystem storage for the cluster is provided by a [GPFS](http://www-03.ibm.com/systems/software/gpfs/) filesystem hosted on Dell servers.  This filesystem is intended for caching local datasets and production storage, rather than long-term data archival.  This storage is shared by all cBio groups, and quotas will be enforced after a friendly user period ends.

### Home directories

Home directories are located in `/cbio/xxlab/home`, where `xxlab` denotes the laboratory designation (e.g. `grlab` or `jclab`).  Once the backup server is activated, home directories will be backed up via frequent snapshotted backups.  Limited backup space is available, so large project datasets that change frequently should not be stored here, or else your group will rapidly run out of backup space.  See "group project directories" below.  

**Please keep only critical files in your home directory to ensure your home directory usage is << 1 TB; otherwise, you will break our frequent remote backups of user home directories.  You can check home directory space usage with `du -sh ~`.  Use "group project directories" for larger backed-up storage.**

### Group shared directories

Group shared directories are located in `/cbio/xxlab/share`, and are intended for storing software or datasets that are shared among the group.  This directory and its contents are made group-writeable by default.  This directory will also be backed up, but less frequently than home directories.

### Group project directories

Group project directories are located in `/cbio/xxlab/projects`, and are intended to host large active research projects that may be shared within the laboratory.  These directories will also be backed up, though less frequently than home directories.

### Non-backup group storage

Groups also have non-backup group storage located in `/cbio/xxlab/nobackup` that can host large dataset mirrors that are not irreplaceable.  These directories will not be backed up.

### Quotas

The total storage space accessible to all groups is limited.  Quotas are not currently enforced, but will be imposed as the disk starts to fill up.  The quotas will be posted here when this occurs.

### Local node scratch space

Each node has 3.3TB of scratch space accessible in `/scratch`.  Note that `/tmp` very limited in space, and only has a few GB free, so you should use `/scratch` as your temporary directory instead.  Node scratch directories are local only to the compute node, are never backed up, are shared amongst all groups, and are only RAID0 (striping) and therefore provide no guarantees of data persistence.

### Snapshots/Backups

1. An independent storage system (consisting of a MD3260 disk array connected to node04) stores rsync-based snapshots of the following directories:
  * /cbio/xxlab/home: taken every 2 hours, available at /cbio/xxlab/snap_home/<snapid>, excludes **/.sge, **/nobackup, **/tmp
  * /cbio/xxlab/share: taken every 6 hours, available at /cbio/xxlab/snap_share/<snapid>, excludes **/.sge
  * /cbio/xxlab/projects: taken every 12 hours, available at /cbio/xxlab/snap_projects/<snapid>, excludes **/.sge, **/TCGA\*.bam, **/CCLE\*.bam
  * /cbio/xxlab/nobackup: taken every 24 hours, available at /cbio/xxlab/snap_nobackup/<snapid>, excludes **/.sge, **/TCGA\*.bam, **/CCLE\*.bam (only continued as long there is sufficient backup space)

2. The same disk array also stores a crashplan-based backup of the following directories:
  * /cbio/grlab/{home,share}: taken continuously, restores available at request from Gunnar Rätsch, excludes ~/tmp, ~/nobackup, \*.bam, \*.sam\*, \*.fastq\*, \*.fq\*, core.\*, .mozilla
  * /cbio/jclab/{home,share}: taken continuously, restores available at request from Gunnar Rätsch, excludes ~/tmp, ~/nobackup
  * /cbio/cllab/{home,share}: taken continuously, restores available at request from Gunnar Rätsch, excludes ~/tmp, ~/nobackup, \*.bam, \*.fastq\*, \*.sam\*
  * /cbio/cslab/{home,share}: taken continuously, restores available at request from Gunnar Rätsch, excludes ~/tmp, ~/nobackup, \*.bam, \*.fastq\*, \*.sam\*
  * /cbio/galab/{home,share}: taken continuously, restores available at request from Gunnar Rätsch
  * /cbio/jxlab/{home,share}: taken continuously, restores available at request from Gunnar Rätsch

### Archives

Archives of finished projects and alike can be accessed at /cbio/xxlab/archives. In order to create a new archive, login to node04, go to /export/archives1/xxlab and move the archive data to this location. Archives are not necessarily snapshotted (hence, be careful!).

### Architecture

The storage subsystem consists of
* 2x [Dell PowerEdge R720](http://www.dell.com/us/business/p/poweredge-r720/pd) metadata servers containing 15K RPM SAS disks, providing metadata redundancy
* 4x [Dell PowerEdge R620](http://www.dell.com/us/business/p/poweredge-r620/pd) file servers with 24GB RAM and [Broadcom 57800 2x10Gb DA/SFP+ network cards](http://accessories.euro.dell.com/sna/productdetail.aspx?c=uk&l=en&s=dhs&cs=ukdhs1&sku=540-11138)
* 4x [Dell PowerVault MD3260](http://www.dell.com/support/Manuals/us/en/19/Product/powervault-md3260) SAS disk arrays each containing 60 3TB 7.2K RPM 6Gbps hot-plug SAS hard drives in 10-disk RAID5 configurations to provide fault tolerance to loss of single disks or an entire drawer of disks

# System access

## Obtaining access

Email Kadeem Ho Sang `<hosangk@mskcc.org>` with your full name, email address, mobile phone number (in case we have to contact you in emergencies during the "friendly user period"), UID/GID, and `ssh` public keys to obtain access.

Your `ssh` public key on *nix systems is generally found in your home directory under one of the following filenames:
```tcsh
~/.ssh/id_rsa.pub
~/.ssh/id_dsa.pub
```
If you do not have such a file, generate an ssh public key:
```tcsh
ssh-keygen -t dsa
```
and follow the prompts.

## Passwords

Password-based login is not currently supported.  Login via activation of trusted `ssh` access is currently the only login method supported.  Your `ssh` public keys for any machines you log in from must be submitted and used for access.

## Logging in

You can `ssh` to `sd.cbio.mskcc.org` to log in:

```tcsh
ssh username@sd.cbio.mskcc.org
```

# Globally-installed software

## Installed software packages

### Matlab

## Modules

The cluster makes use of a `module` environment for managing software packages where it is important to provide users with several different versions.  The `module` environment makes it easy to configure your software versions quickly and conveniently.

To see the various options available, type
```tcsh
> module
```
To list currently loaded modules and versions:
```tcsh
> module list
Currently Loaded Modulefiles:
  1) gcc/4.8.1        2) mpich2_eth/1.5   3) cuda/5.5         4) cmake/2.8.10.2
```
To list all available modules that can be loaded:
```tcsh
> module avail
```
To add a new module, use `module add`:
```tcsh
> module add cuda/5.5
```
The number that comes after the module name followed by a slash is the version number of the software.
More information about available modules can be obtained with the `module show` command:
```tcsh
> module show cuda/5.5
-------------------------------------------------------------------
/etc/modulefiles/cuda/5.5:

module-whatis    cuda 
module-whatis    Version: 5.5 beta 
module-whatis    Description: cuda toolkit 
prepend-path     PATH /usr/local/cuda-5.5/bin 
prepend-path     LD_LIBRARY_PATH /usr/local/cuda-5.5/lib:/opt/cuda-5.5/lib64 
-------------------------------------------------------------------
```

## Requesting installation of additional software

# Compiling code on the cluster

# Running jobs on the cluster

## Batch queue system overview
The batch queue system is still undergoing trials and tuning.  We currently use the [slurm](https://computing.llnl.gov/linux/slurm/) batch queue system (see below).

## Submitting jobs to the batch queue system

Example single CPU job with 24-hour time limit:
```tcsh
#!/bin/tcsh
#  Batch script for single thread CPU job.
#
#SBATCH --job-name=jobname
#SBATCH --time=12:00:00
#SBATCH --partition=batch
#SBATCH --nodes=1
#SBATCH --ntasks-per-node=1
#SBATCH --output=slurm-%j.stdout
#SBATCH --error=slurm-%j.stderr

progname
```

Example 6-process MPI job with 12-hour time limit:
```tcsh
#!/bin/tcsh
#  Batch script for single thread CPU job.
#
#SBATCH --job-name=jobname
#SBATCH --time=12:00:00
#SBATCH --partition=batch
#SBATCH --nodes=1
#SBATCH --ntasks-per-node=6
#SBATCH --output=slurm-%j.stdout
#SBATCH --error=slurm-%j.stderr

mpirun -bootstrap slurm progname
```
where the `-bootstrap slurm` instructs the hydra `mpirun` version to take information about the number of processes to launch from the environment variables set by slurm.

## Submitting GPU jobs to the batch queue system

Example:
```tcsh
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

# This environment variable currently needs to be manually set to work around a slurm bug.
SETENV CUDA_VISIBLE_DEVICES 0,1,2,3

mpirun -bootstrap slurm progname [arguments...]
```

Using less than 4 GPUs requires CUDA_VISIBLE_DEVICES be set by hand for each GPU number due to a bug in how slurm currently numbers GPU devices.

## Monitoring batch jobs

### slurm job monitoring commands

`qstat` will print out information about what is running in the queue, and takes typical arguments such as `-u username`.

`sinfo` will print useful information about the queue:
```tcsh
> sinfo
PARTITION AVAIL  TIMELIMIT  NODES  STATE NODELIST
batch*       up   infinite      3  down* gpu-1-[12-13,15]
batch*       up   infinite      2  drain gpu-2-7,gpu-3-9
batch*       up   infinite     24    mix gpu-1-[4-11,14,16-17],gpu-2-[4-6,8-17]
active       up    2:00:00      3  down* gpu-1-[12-13,15]
active       up    2:00:00      2  drain gpu-2-7,gpu-3-9
active       up    2:00:00     24    mix gpu-1-[4-11,14,16-17],gpu-2-[4-6,8-17]
gpu          up   infinite      3  down* gpu-1-[12-13,15]
gpu          up   infinite      2  drain gpu-2-7,gpu-3-9
gpu          up   infinite     24    mix gpu-1-[4-11,14,16-17],gpu-2-[4-6,8-17]
```
`sinfo -l` provides this information in a "long" form.

`scontrol show node` will show information about the status and capabilities of all nodes.

## Interactive jobs

You can use `srun --pty -I --partition=active` to start interactive jobs.

Example: To start an interactive job with time limit of 1 hour, using up to 1GB of memory, requesting one GPU (GTX-Titan), and starting the `tcsh` shell: 
```
srun --pty -I --mem=1000M --partition=active --gres=gpu:1 --constraint=gtxtitan tcsh
```