####  Why does Java die with memory errors?

When running `java` on the login node (`hal.cbio.mskcc.org` or `mskcc-ln1`), you might see
```
[chodera@mskcc-ln1 ~]$ java
Error occurred during initialization of VM
Could not reserve enough space for object heap
Could not create the Java virtual machine.
```
or
```
java --version
Unrecognized option: --version
Error: Could not create the Java Virtual Machine.
Error: A fatal exception has occurred. Program will exit.
```
To prevent resource consumption by users trying to run compute-intensive processes on the login node, restrictive shell limits have been set.  In this case, `java` by default requests more memory than is allowed by the shell settings, leading to immediate termination.

Instead, to use `java` interactively, request an [interactive job](https://github.com/cBio/cbio-cluster/wiki/MSKCC-cBio-Cluster-User-Guide#interactive-jobs), e.g.:
```
qsub -I -q active -l walltime=04:00:00 -l nodes=1:ppn=1
```
You will then be able to run Java normally.

You can also use Java through the [batch queue system](https://github.com/cBio/cbio-cluster/wiki/MSKCC-cBio-Cluster-User-Guide#batch-queue-system-overview).
