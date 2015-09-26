####  Why does Java on mskcc-ln aka Hal say this when I run it?
```
java --version
Unrecognized option: --version
Error: Could not create the Java Virtual Machine.
Error: A fatal exception has occurred. Program will exit.
```

The shell limits on the machine known as Hal have been set per PI request to a level that prevent java (and many other items that ask for a certain level of memory and stack) from exec'ing. This is to discourage the use of the head node for jobs that may interfere with others. You are advised to start an interactive login on node (`qsub -I`) to run such items even if you are just testing.

