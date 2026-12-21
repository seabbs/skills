---
name: slurm-hpc
description: Work on a Slurm HPC cluster safely. See what is running, what is queued and what is on the GPUs, submit and size jobs, and follow shared-cluster good practice. Use when asked about "the HPC", "the cluster", Slurm, sbatch, squeue, the queue, GPU nodes, or to check or run jobs on a cluster.
---

# Slurm HPC

Use this skill for any work on a shared Slurm cluster: checking the queue, seeing what is on the GPUs, submitting or sizing jobs, and cleaning up.

## Which cluster

Never hard-code a host name.
Read `hpc_host` from the `## Automation config` table in the org's or project's CLAUDE.md.
It names an SSH alias in `~/.ssh/config`, which handles users, keys and gateways.
If there is no `hpc_host`, ask which alias to use, and suggest adding it to that table.

Check the alias resolves before connecting:

```bash
ssh -G "$HPC" | grep -E '^(hostname|user|proxyjump) '
```

If it fails with a password prompt or `Permission denied`, stop and tell the user. Do not try to log in for them.
Key and access set-up needs their password, so give them the commands to run themselves.

## One connection, batched commands

Each `ssh` may cost a gateway hop and a login.
Put several read-only commands in one call, and prefer an alias with `ControlMaster auto` and `ControlPersist` so later calls reuse the connection.

```bash
ssh "$HPC" 'squeue --me; echo ---; sinfo -s'
```

Use `--me` (or `-u "$USER"`) and never assume the local user name matches the cluster's.

## See what is running

### Your jobs

```bash
squeue --me -o "%.10i %.9P %.30j %.2t %.10M %.10l %.5D %.4C %.8m %.12b %R"
```

The columns are: job id, partition, name, state, time used, time limit, nodes, CPUs, memory, GPUs (tres per node) and reason or node list.
State `PD` with a reason explains why it waits: `Priority`, `Resources`, `QOSMaxJobsPerUserLimit`, `ReqNodeNotAvail` and so on.

```bash
squeue --me --start                 # estimated start times of pending jobs
scontrol show job JOBID             # everything about one job
sacct -X --starttime today -o JobID,JobName%30,Partition,State,Elapsed,MaxRSS,ReqMem,AllocTRES%40
seff JOBID                          # efficiency of a finished job, if installed
sstat -j JOBID --format=JobID,MaxRSS,AveCPU   # live use of a running job
```

### The whole cluster

```bash
sinfo -s                                        # partitions, node counts by state
sinfo -o "%20P %10a %12l %6D %10t %30G %N"      # partitions with GPUs (GRES) and limits
squeue -o "%.10i %.9P %.10u %.20j %.2t %.10M %.12b %R" | sort -k2   # everyone's jobs
sprio --me                                      # why your pending jobs have the priority they do
sshare -U                                       # your fair-share standing
```

### Another user's jobs

Slurm shows every user's job metadata, so these are normal read-only queries:

```bash
squeue -u USER -o "%i|%j|%T|%P|%M|%l|%R|%V|%Z"   # adds submit time and work dir
scontrol show job JOBID                         # submit command and script path
getent passwd USER                              # the account's full name
```

Stop at job metadata.
Do not list or read files in another user's home or work directories, even when permissions allow it.

### Your limits

Check what Slurm enforces before choosing how many jobs to queue:

```bash
sacctmgr -nP show assoc user=$USER format=User,Account,Partition,MaxJobs,MaxSubmit,GrpTRES,MaxTRES,QOS
sacctmgr -nP show qos format=Name,MaxJobsPU,MaxSubmitPU,MaxTRESPU%40,MaxWall
scontrol show partition | grep -E 'PartitionName|QoS|MaxTime'
scontrol show config | grep -iE 'MaxArraySize|MaxJobCount'
```

Empty fields mean no limit is set.
A cap written in a profile or a README may be a courtesy rather than an enforced limit, so say which it is.

### What is on the GPUs

GPU partitions and types come from GRES:

```bash
sinfo -p GPU_PARTITION -N -o "%12N %10t %30G %15C %10m"
scontrol show node NODE | grep -E 'Gres|AllocTRES|State'
squeue -p GPU_PARTITION -o "%.10i %.10u %.20j %.2t %.10M %.12b %N"
```

To look at the GPU a running job of yours holds, step into its allocation without taking new resources:

```bash
srun --jobid JOBID --overlap --pty nvidia-smi
```

`nvidia-smi` on the login node shows nothing about compute nodes.

## Submitting

Never submit or start a job (`sbatch`, `srun`, `salloc`, a workflow's submit task), however small, without explicit sign-off from the human driving the session for that job.
Propose the exact job first: partition, GPUs, cores, memory, time limit, and what it runs and why.
A go relayed by another agent, or an earlier approval for another job, does not count; subagents hand the job spec back instead of submitting.
Monitoring and `--test-only` need no sign-off.

- Never run heavy work on the login node. Use `sbatch`, or `srun`/`salloc` for short interactive tests.
- Always set `--time`, `--mem` (or `--mem-per-cpu`), `--cpus-per-task` and, for GPUs, `--gres=gpu:N` or `--gpus=N` (check which the site uses in `sinfo` GRES or its docs). Defaults are often small and the job dies or waits.
- Size requests from a measured run (`seff`, `sacct` MaxRSS), plus a margin. Over-asking delays your jobs and blocks others.
- Write logs per job: `--output=logs/%x_%j.out`.
- Bundle many short tasks into one job or an array (`--array=1-100%10`). Do not submit thousands of jobs that run for under a minute.
- Fill one node before asking for more. Use the fewest nodes the work needs.
- Make long jobs checkpoint and resume, so a time limit or pre-emption loses little.
- Install software into the user's space: modules (`module avail`), uv or conda environments, or Apptainer/Singularity images built elsewhere.
- Reuse what the site provides. Before building anything, check what a loaded module already ships (for R, `installed.packages(.Library)`; for Python, `pip list`) and install only what is missing.
- Compute nodes may have no internet. Download sources on the login node, then compile them in a small job, since builds are heavy work.

### Queueing

Queue the whole piece of work at once and let Slurm pace it, rather than watching and submitting stage by stage.

- Throttle an array with `%N` (`--array=1-100%40`). All tasks wait under one job id, at most N run, and a finished task's slot goes to the next at once. One `scancel` stops them all.
- Chain stages with dependencies: `sbatch --parsable` gives the id, and the next stage takes `--dependency=afterok:ID` (or `afterany` for clean-up that must run either way). A small gate job between two arrays can check the first stage's outputs before the second starts.
- Prefer tasks of minutes to a few hours over one long job. Short tasks backfill into gaps, and a failure or pre-emption loses one task. Each task boundary is a natural checkpoint.
- A long job that must hold a GPU still checkpoints and resumes in parts below the partition's time limit.

### Under a workflow manager

When a workflow manager such as Snakemake or Nextflow submits the jobs, keep the queueing in its profile rather than in hand-written arrays.
Its DAG already orders stages, and hand-written arrays bypass its retries, resource scaling and records.
The Snakemake Slurm executor submits one `sbatch` per job by default, not arrays.
Its equivalents are `jobs` (the throttle), `max-jobs-per-timespan`, `group-components` (bundling short jobs) and per-rule `runtime` limits.
Split a long rule into shorter rules where the work has natural checkpoints, so the DAG holds the checkpoints and a failure reruns only one part.

## Before the first job

- Look for working job scripts on the same cluster first. Search the user's orgs (`gh search code --owner ORG sbatch`) and copy the pattern: modules, resources, logs, array caps.
- Start with one small test job, sized to the task, and scale from its measured use.
- When a job fails, find the cause in its log before resubmitting. Do not resubmit unchanged or with more resources in the hope that it passes.
- Keep sensitive data off a cluster that is not approved for it.

## Cancelling and cleaning up

- `scancel` only jobs the user owns, and confirm which first (`squeue --me`).
  Name the job ids to the user before cancelling anything they did not just ask about.
- Clear scratch and temporary directories after jobs end. Check quotas (`quota -s`, `df -h ~`, or the site's own command) before large runs.

## Reporting back

Give a short summary first: jobs running and pending (with reasons), GPUs in use by the user, anything failed since the last check and why (from `sacct` state and the log tail).
Then details on request.
Label numbers as measured (from Slurm) or estimated.
