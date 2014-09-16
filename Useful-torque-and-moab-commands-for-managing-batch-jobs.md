These commands can be found at the following paths (put these in your PATH environment variable):
```
/opt/torque/bin
/opt/moab/bin
```

```
mdiag -p            # show priorities for eligible jobs
mdiag -p -v         # show priorities for eligible and active jobs

showstats           # show useful stats for the whole cluster, 
                    # including the number of active/total cpu cores
showstart           # show estimated start time, based on requested job times
checkjob [jobid]    # show info on current status of job. Can be useful 
                    # working out why a job is not starting. Use -v flag 
                    # for detailed per-node info.

qstat -t            # expands array jobs

mjobctl -s [jobid]  # suspend job
mjobctl -r [jobid]  # resume job
```