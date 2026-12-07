# Rudens: Moving from Moab/Torque to Slurm

This guide is for users of the old cluster. Your old job scripts will not run on Rudens as they are, but most of them change line by line. The quickest way: give your old script to an AI with the conversion prompt from [Rudens: Getting help from AI](rudens-ai-prompts.md), then test the result with a short run.

For everything that is not about the old cluster (getting an account, connecting, budget), see [Rudens: User guide](rudens-user-guide.md).

## 1. What changes for you

| | Old cluster | Rudens |
|---|---|---|
| Account | Old Linux account | New account, given through Waldur (User guide, section 2) |
| Files | Old home folder | Copied to your new home folder by HPC Centre staff on request |
| SSH keys | Installed on the cluster | Added by you in Waldur (User guide, section 3.2) |
| Budget | EUR in MAM | Core H in Waldur (User guide, section 6) |
| Scheduler | Torque (`qsub`, `#PBS`) | Slurm (`sbatch`, `#SBATCH`) |
| Browser access | Open OnDemand | Open OnDemand |
| Software | `module load ...` | `module load ...`, but names and versions may differ |

Your new username and account are on your Rudens resource page in Waldur.

![The resource page: username and account.](../images/waldur_resource.png)

## 2. Commands: old → new

| I want to… | Old (Torque / Moab / MAM) | New (Slurm) |
|---|---|---|
| Submit a job | `qsub job.pbs` | `sbatch job.sh` |
| Get an interactive session | `qsub -I` | `srun --pty bash` (with `--account`, `--partition`, `--time`) |
| See my jobs | `qstat -u $USER` / `showq -u $USER` | `squeue --me` |
| See all jobs | `qstat -a` / `showq` | `squeue` |
| Details of one job | `qstat -f <id>` / `checkjob <id>` | `scontrol show job <id>` |
| When will it start? | `showstart <id>` | `squeue -j <id> --start` |
| Cancel a job | `qdel <id>` / `canceljob <id>` | `scancel <id>` |
| Hold / release a waiting job | `qhold <id>` / `qrls <id>` | `scontrol hold <id>` / `scontrol release <id>` |
| Change a waiting job | `qalter` | `scontrol update job=<id> TimeLimit=...` (you can only lower values) |
| Look at output while running | `qpeek <id>` | Not needed; output is written live: `tail -f <file>.out` |
| Finished jobs | `tracejob <id>` | `sacct -j <id>` |
| Queues and nodes | `qstat -Q` / `pbsnodes` / `showbf` | `sinfo` |
| Check budget | `mam-balance` | Waldur (User guide, section 6) |
| My accounts | `mam-list-accounts` | Waldur, or `sacctmgr show assoc user=$USER` |

## 3. Script lines: old → new

Every line that starts with `#PBS` becomes a line that starts with `#SBATCH`.

| What | Old `#PBS` line | New `#SBATCH` line |
|---|---|---|
| Job name | `-N name` | `--job-name=name` |
| Who pays | `-A myproject` | `--account=<account>` (new name, from Waldur) |
| Queue | `-q batch` | `--partition=cpu` or `--partition=gpu` |
| Run time | `-l walltime=12:00:00` | `--time=12:00:00` (longest allowed on Rudens: 24:00:00) |
| Computers and cores | `-l nodes=2:ppn=16` | `--nodes=2 --ntasks-per-node=16` |
| Cores anywhere | `-l procs=32` | `--ntasks=32` |
| One program, many cores | `-l nodes=1:ppn=16` | `--ntasks=1 --cpus-per-task=16` |
| Memory | `-l mem=64gb` | `--mem=64G`, **per node**, not for the whole job |
| Memory per core | `-l pmem=4gb` | `--mem-per-cpu=4G` |
| GPUs | `-l nodes=1:ppn=8:gpus=1` | `--gres=gpu:1` |
| Whole computer only for me | `-l naccesspolicy=singlejob` | `--exclusive` |
| Output file | `-o file` | `--output=file` |
| Error file | `-e file` | `--error=file` |
| Output and errors in one file | `-j oe` | Nothing; this is already the default |
| Copy my environment | `-V` | Nothing; this is already the default |
| Many similar jobs (array) | `-t 1-100` | `--array=1-100` |
| Start after another job | `-W depend=afterok:<id>` | `--dependency=afterok:<id>` |
| Email | `-m`, `-M` | Remove; email notifications are not set up |

**Variables inside the script:**

| Old | New | Note |
|---|---|---|
| `$PBS_JOBID` | `$SLURM_JOB_ID` | |
| `$PBS_JOBNAME` | `$SLURM_JOB_NAME` | |
| `$PBS_O_WORKDIR` | `$SLURM_SUBMIT_DIR` | Usually not needed: the job already starts in the folder you submitted from |
| `$PBS_ARRAYID` | `$SLURM_ARRAY_TASK_ID` | |
| `$PBS_NP` | `$SLURM_NTASKS` | Number of tasks (MPI processes) |
| `$PBS_NUM_NODES` | `$SLURM_JOB_NUM_NODES` | |
| `$PBS_NODEFILE` | none | Not needed if you start MPI with `srun` |
| none | `$SLURM_CPUS_PER_TASK` | Cores you asked for |

## 4. Things that work differently

1. **Starting folder.** Old jobs started in your home folder. Slurm jobs start in the folder where you ran `sbatch`. If your script expects to start in your home folder, add `cd ~` or the full path.
2. **Memory is per computer.** An old job with `-l mem=64gb` on 2 computers becomes `--mem=32G`, not `--mem=64G`.
3. **Starting MPI programs.** Simply `srun ./program`.
4. **Output file.** Instead of `name.o12345` and `name.e12345` you get one file, `slurm-12345.out` (or the name you set), and it fills up while the job runs.
5. **Software.** Check every `module load` line with `module avail`; names and versions may be different. Programs you compiled yourself may need to be compiled again.
6. **Clean start.** Put `module purge` at the top of your script, so the job does not depend on what you had loaded when you submitted it.

## 5. Example: the same job, old and new

Old (Torque/Moab):

```
#!/bin/bash
#PBS -N simulation
#PBS -A myproject
#PBS -q batch
#PBS -l nodes=2:ppn=24
#PBS -l walltime=24:00:00
#PBS -l mem=96gb
#PBS -j oe

cd $PBS_O_WORKDIR
module load openmpi
mpirun -np $PBS_NP -machinefile $PBS_NODEFILE ./simulate input.dat
```

New (Slurm):

```
#!/bin/bash
#SBATCH --job-name=simulation
#SBATCH --account=<account>
#SBATCH --partition=cpu
#SBATCH --nodes=2
#SBATCH --ntasks-per-node=24
#SBATCH --time=24:00:00
#SBATCH --mem=48G              # per node: 96 GB / 2
#SBATCH --output=%x-%j.out

module purge
module load <openmpi-module>
srun ./simulate input.dat
```

Then submit it with `sbatch job.sh` and follow it with `squeue --me` (User guide, section 5).
