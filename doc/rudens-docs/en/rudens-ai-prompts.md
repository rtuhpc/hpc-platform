# Rudens: Getting help from AI

AI assistants (ChatGPT, Claude, Gemini, Copilot and others) can convert old scripts, write new ones and explain errors. They give much better answers when they know how Rudens works, so this guide gives you ready prompts (texts to paste) that tell them.

## 1. Before you start

**Never paste into an AI:**

- passwords, SSH private keys (the file without `.pub`), tokens or other secrets;
- personal data, patient data, or data your contract says is confidential;
- other people's files without their permission.

Usernames, job IDs, job scripts and error messages are fine.

**AI can be wrong.** Always read what it gives you, test it with a short run first, and never run a command it suggests with `sudo`, or one that deletes files, unless you understand it.

**How to use the prompts, in 4 steps:**

1. Start a new chat with the AI.
2. Copy **Prompt 0** (the Rudens context) and paste it.
3. Below it, paste the prompt for your task and fill in your part (your script, error or description).
4. Send. Check the answer, test it with a short run, and ask follow-up questions in the same chat.

![Prompt 0 pasted into a new chat, with the task prompt below it.](../images/ai_chat_prompts.png)

## 2. Prompt 0: Rudens context (paste this first, every time)

```
You are helping a researcher use the Rudens HPC cluster at Riga Technical University. Explain simply, step by step, and avoid jargon.

Facts about Rudens (use only these; do not invent anything else):
- Scheduler: Slurm. Moab, Torque, PBS and MAM are NOT available; never suggest qsub, qstat, msub, showq, checkjob or #PBS lines.
- Operating system: AlmaLinux 9. Software is loaded with "module load <name>"; the user can list it with "module avail".
- Partitions: cpu and gpu, both with a 24-hour limit. There is no debug partition.
- Every job must set --account, --partition and --time. The account is shown on the user's Rudens resource page in Waldur (or checked with: sacctmgr show assoc user=$USER format=account%30).
- Budget is counted in Core H: 1 CPU core for 1 hour = 1 Core H; 1 GPU for 1 hour = 12 Core H. Jobs are charged for reserved resources x actual run time.
- --mem is per node (per computer), not per job.
- MPI programs are started with "srun ./program", not mpirun with a machinefile.
- Email notifications (--mail-type) are not set up; do not use them.
- Jobs start in the directory where sbatch was run.
- squeue shows ST = PD (waiting) or R (running); finished jobs disappear from squeue and are seen with sacct.
- Heavy computations must not run on the login node; they must be Slurm jobs.
- Users have no admin rights: never suggest sudo, installing system packages, or editing Slurm settings.

How to answer:
- If you need information you don't have (a module name, the account name, an error message), ask me for it or tell me which command to run to find it. Do not guess names of modules, partitions or accounts.
- When you give a job script, give the complete script, ready to save, with a short comment on each #SBATCH line.
- If the problem looks like something only administrators can fix (budget, access, broken nodes, missing software), say so and tell me to contact hpc.support@rtu.lv with the job ID.
- Answer in the language I write in.
```

## 3. Prompt 1: Convert my old script to Slurm

Paste Prompt 0, then this, then your old script where it says so.

```
Convert my old Torque/Moab job script (below) into a Slurm job script for Rudens.

My Slurm account (from Waldur): <write your account here, or "I don't know">

Rules for the conversion:
- Replace every #PBS line with the matching #SBATCH line:
  -N -> --job-name; -A -> --account (use MY account above, not the old one); -q -> --partition (choose from the Rudens partitions);
  -l walltime -> --time; -l nodes=X:ppn=Y -> --nodes=X --ntasks-per-node=Y (or --ntasks=1 --cpus-per-task=Y for a single multi-threaded program);
  -l procs -> --ntasks; -l mem -> --mem divided by the number of nodes; -l pmem -> --mem-per-cpu; gpus=N -> --gres=gpu:N;
  -t -> --array; -W depend=afterok:ID -> --dependency=afterok:ID; -o/-e -> --output/--error.
  Remove -j oe, -V, -m and -M (not needed or not available).
- Replace PBS variables: PBS_JOBID -> SLURM_JOB_ID, PBS_ARRAYID -> SLURM_ARRAY_TASK_ID, PBS_NP -> SLURM_NTASKS, PBS_NUM_NODES -> SLURM_JOB_NUM_NODES, PBS_JOBNAME -> SLURM_JOB_NAME.
- Remove "cd $PBS_O_WORKDIR" (Slurm already starts in the submit directory).
- Replace "mpirun ... -machinefile $PBS_NODEFILE ..." with "srun ...". If OMP_NUM_THREADS is set, set it to $SLURM_CPUS_PER_TASK.
- Add "#SBATCH --output=%x-%j.out" so the output file is named <job name>-<job ID>.out.
- Add "module purge" before the first module load. Keep module names as they are but mark each one with "# CHECK: run module avail".
- Keep everything else (my program, its arguments, my file paths) exactly as it is.
- If something in my script has no clear Slurm equivalent, do not guess: keep it as a comment marked "# TODO" and explain it.

Give me:
1. The complete new script, ready to save as job.sh.
2. A short list of what you changed and why, in plain words.
3. A list of things I must check or fill in myself.
4. The estimated maximum cost in Core H (reserved cores and GPUs x time limit).
5. The commands to submit it and check that it runs.

My old script:
<paste your whole old script here>
```

Then save the result as `job.sh`, fix anything on its "check" list, and run it once with a short `--time` and small input before the real run.

## 4. More prompts

Always paste Prompt 0 first.

**Prompt 2: Write a new job script**

```
Write a Slurm job script for Rudens.
What I want to run: <describe your program, e.g. "a Python script analysis.py that uses numpy">
How I run it on my own computer: <the command, e.g. python analysis.py data.csv>
Does it use several cores / MPI / a GPU? <yes / no / don't know>
How long does it take on my computer, and how much memory does it need? <estimate or "don't know">
My account: <account>
Ask me questions first if you need more information. Then give the complete script and its estimated maximum cost in Core H.
```

**Prompt 3: My job failed**

```
My Slurm job on Rudens did not work. Explain what went wrong in plain words and tell me exactly what to change.
My job script:
<paste job.sh>
The last 50 lines of the output file (run: tail -n 50 <file>.out):
<paste>
The output of: sacct -j <jobID> --format=jobid,state,exitcode,maxrss,elapsed,reqmem
<paste>
```

**Prompt 4: My job is waiting too long**

```
My Slurm job on Rudens has been waiting for a long time. Tell me whether this is normal, something I should fix in my script, or something I should report to the administrators.
The output of: squeue --me
<paste>
The output of: scontrol show job <jobID>
<paste>
```

**Prompt 5: How much will this cost?**

```
Estimate how many Core H this job will use at most (reserved resources x time limit) and suggest how to make it cheaper without making it slower.
<paste job.sh>
```

## 5. When to ask a person instead

Write to <hpc.support@rtu.lv> (with your username and job ID) when:

- you can't sign in, or your account, project or username is missing;
- your project needs more Core H;
- the AI says the problem needs an administrator;
- software you need is not in `module avail`;
- the AI's suggestions did not help after two or three tries; include what you tried.
