# Rudens: User guide

This guide takes you from no account to your first finished job on the Rudens (RUDENSv2) cluster at Riga Technical University, and explains what jobs cost. Read sections 1–5 in order the first time; later, sections 8 and 9 are the ones you will come back to.

Two other guides belong with this one:

- [Rudens: Moving from Moab/Torque to Slurm](rudens-moving-from-torque.md), for users of the old cluster.
- [Rudens: Getting help from AI](rudens-ai-prompts.md), ready prompts for ChatGPT, Claude and other assistants.

## 1. Words you need

| Word | What it means |
|---|---|
| Project | Your research group in Waldur. It has members and a budget. |
| Resource | Your project's place on Rudens. Its page in Waldur shows your username, your account and the budget. |
| Account | Which project pays for a job. You write it in every job script as `--account=<account>`. It is shown on the resource page. |
| Username | Your login name on the cluster. |
| Job | One run of your program on the cluster. Every job gets a number, the job ID. |
| Partition | Which kind of computers the job runs on: `cpu` or `gpu`. |
| Time limit | The longest your job may run. When it is reached, the job is stopped. |
| Core H | The unit your budget is counted in: 1 CPU core for 1 hour. See section 6. |

## 2. Get access

Access to Rudens is managed in **Waldur** at <https://nohap.hpc-net.lv/>.

1. **Get an invitation.** Your group leader invites you to the project in Waldur. You get an email saying you have been invited to join the project; open the link in it. The invitation expires after the date in the email; if it has expired, ask for a new one.
2. **Sign in.** Choose how to sign in:
    - **Latvian Academic Identity Federation (LAIFE)** if your institution is a LAIFE member, such as RTU. Sign in with your institution account.
    - **MyAccessID (GÉANT)** if your institution is not in LAIFE: you sign in with eParaksts or an eID card instead (section 2.1).
3. **Accept the terms.** The first time, Waldur asks you to tick *I agree to the Terms of Service and Privacy Policy*.
4. **Open your resource.** Open the project. Under **Active limit-based resources**, click your resource (offering **RTU RUDENSv2**).

![The invitation email from Waldur.](../images/waldur_invite_email.png)

![The Waldur sign-in page: LAIFE, or MyAccessID for eParaksts/eID.](../images/waldur_login.png)

![The first time, tick the box to accept the terms.](../images/waldur_terms.png)

![The project page in Waldur. Your Rudens resource is listed under Active limit-based resources.](../images/waldur_project.png)

The resource page shows everything you need later: your **username**, your **account** for job scripts, the buttons to open Open OnDemand, the ready-made SSH command and how much of the budget is used.

![The resource page: username, account, Access resource button and budget.](../images/waldur_resource.png)

**Group leaders** add and remove members in the project under **Team → Add**: **Invite by mail** sends the invitation email above.

![Team tab of a project: Add → Invite by mail or Member.](../images/waldur_team.png)

**Starting a new project.** For now, HPC Centre staff set up new projects. The project leader writes to <hpc.support@rtu.lv> with the project name and roughly how many Core H the project needs.

**Used the old cluster?** You get a new account on Rudens. On request, HPC Centre staff copy your files from the old cluster into your new home folder. Check that everything is there and tell us if something is missing. To convert your old job scripts, see [Rudens: Moving from Moab/Torque to Slurm](rudens-moving-from-torque.md).

### 2.1 Sign in with eParaksts or eID (MyAccessID)

Use this if your institution is not in LAIFE. You need eParaksts Mobile, a Latvian eID card or another EU electronic identity. You register once; after that, steps 1–4 of this list are enough.

1. On the Waldur sign-in page, choose **MyAccessID (GÉANT)**.
2. On the MyAccessID page, choose **Login with eIDAS**.
3. Under **Choose your eID country**, choose **Latvia** (or the country of your eID). The page says the Swedish Research Council (Vetenskapsrådet) asks for authentication; this is expected.
4. On the Latvian sign-in page (*Vienotais pieteikšanās modulis*), tick the consent box and sign in with **eParaksts Mobile**, **eID** or **eID Scan**.
5. The **Register MyAccessID Identity** form opens with your name filled in. In **E-mail**, enter **the same address the invitation was sent to**. Tick all the boxes and click **Submit**.
6. MyAccessID asks you to verify your email. Open the email from MyAccessID (sender `no-reply@eduteams.org`, subject *Email address verification*), click the link, and click **Continue** on the page that opens.
7. You are sent back to Waldur. Continue with step 3 above (accept the terms).

**[TODO: the MyAccessID registration form asks users to accept the LUMI General Terms of Use and Puhuri data processing; confirm with the MyAccessID/Puhuri side that this is expected for Rudens users.]**

![Step 2: Login with eIDAS.](../images/myaccessid_eidas.png)

![Step 3: choose the country of your eID.](../images/eidas_country.png)

![Step 4: sign in with eParaksts Mobile, eID or eID Scan.](../images/vpm_login.png)

![Step 5: enter the email the invitation was sent to, tick all boxes, Submit.](../images/myaccessid_register.png)

![Step 6: check your mailbox, click the link, then Continue.](../images/myaccessid_verify_needed.png)

![After you click the link in the email: Email verification → Continue.](../images/myaccessid_verified.png)

If the email does not arrive, check the spam folder; the yellow box has a button to send it again.

## 3. Connect

There are two ways to work. Both reach the same cluster, the same files and the same budget, and you can switch between them at any time.

| | In the browser (Open OnDemand) | In a terminal (SSH) |
|---|---|---|
| How to open | Resource page in Waldur → **Access resource → HTTPS OOD portal** | `ssh <username>@login01.hpc-net.lv`; the exact command is on the resource page |
| Needs setup | No | Yes: an SSH key (section 3.2) |
| Good for | Managing files, quick jobs, a terminal without installing anything, a graphical desktop | Scripts, copying large data, users who already know the command line |

**One rule for both:** the login node, where you land when you log in, is shared by everyone. Use it to edit files and submit jobs. Do not run long or heavy calculations there; run them as jobs (section 5). Heavy programs started on the login node may be stopped.

### 3.1 Open OnDemand (in the browser)

On your resource page in Waldur, click **Access resource → HTTPS OOD portal**. Open OnDemand opens in a new tab.

![Opening Open OnDemand from the resource page.](../images/waldur_ood_link.png)

![The Open OnDemand menus.](../images/ood_menus.png)

| Menu | What you can do |
|---|---|
| **Files → Home Directory** | See, upload, download, edit and delete your files. Best for small files. |
| **Jobs → Active Jobs** | See your running and waiting jobs, and cancel them. |
| **Jobs → Job Composer** | Create a job, edit its script and submit it. |
| **Clusters → SLURM Shell Access** | A terminal in the browser, the same as connecting with SSH. |
| **Interactive Apps → Desktop** | A graphical desktop on a compute node. It uses your budget while it is open. |

![Clusters → SLURM Shell Access opens a terminal on the login node.](../images/term_shell.png)

### 3.2 SSH (terminal)

An SSH key is like a personal key to the cluster. It has two parts: a **private** part that never leaves your computer, and a **public** part that you give to Waldur. You set it up once per computer.

**Step 1: create the key.** Open a terminal (on Windows: *PowerShell*) and run:

```
ssh-keygen -t ed25519
```

Press Enter to accept the suggested location, then type a passphrase (a password for the key) twice. If you already have a key from the old cluster, you can skip this step and reuse it.

![ssh-keygen: press Enter for the location, then type a passphrase twice.](../images/term_ssh_keygen.png)

**Step 2: give the public part to Waldur.** Show it with:

```
cat ~/.ssh/id_ed25519.pub
```

![The public key: one line starting with ssh-ed25519.](../images/term_ssh_pubkey.png)

Copy the whole line (it starts with `ssh-ed25519`). In Waldur, open your user menu → **Credentials → SSH keys → Add key**, paste the line, give the key a name like `my-laptop`, and click **Import key**. It takes about 10 minutes to reach the cluster.

![User menu → Credentials → SSH keys.](../images/waldur_user_menu.png)

![The SSH keys page: click Add key.](../images/waldur_ssh_keys.png)

![Paste the public key, give it a name and click Import key.](../images/waldur_ssh_add_key.png)

**Step 3: connect.** Copy the command from your resource page in Waldur (**Getting started → Access using SSH**). It looks like this:

```
ssh <username>@login01.hpc-net.lv
```

![The ready-to-copy SSH command on the resource page.](../images/waldur_ssh_command.png)

The first time, you are asked to confirm the server; type `yes`.

![The first connection: type yes to trust the server.](../images/term_ssh_first_login.png)

Lost a laptop? Delete that key in Waldur and it stops working.

**Never share** the private key file (`id_ed25519`, the one without `.pub`): not with colleagues, not with HPC staff, not with an AI.

## 4. Copy files

**Small files:** use **Files** in Open OnDemand. Drag and drop to upload, click to download.

![Files in Open OnDemand: New File, Upload, Download and Open in Terminal.](../images/ood_files.png)

**Large files or many files:** use `rsync` from a terminal on your own computer. If the connection breaks, run the same command again and it continues where it stopped.

```
# from your computer to Rudens
rsync -avP ./my-data/ <username>@login01.hpc-net.lv:~/my-data/

# from Rudens to your computer
rsync -avP <username>@login01.hpc-net.lv:~/results/ ./results/
```

![rsync shows progress for each file and a summary at the end.](../images/term_rsync.png)

## 5. Your first job

You do not start heavy programs on the login node directly. You write a short **job script** that says what to run and what it needs, and **Slurm** (the scheduler) runs it as soon as the resources are free.

Every job script must set three things: `--account`, `--partition` and `--time`.

**Partitions on Rudens:**

| Partition | For | Longest job |
|---|---|---|
| `cpu` | Normal jobs | 24:00:00 |
| `gpu` | Jobs that use GPUs | 24:00:00 |

**Which account do I use?** The account is shown on your resource page in Waldur. In a terminal you can list your accounts with:

```
sacctmgr show assoc user=$USER format=account%30,partition,qos%30
```

![Example output: one account you can use.](../images/term_sacctmgr.png)

**Step 1: write the script.** Create a file called `job.sh` (in Open OnDemand: **Files → New File**; in a terminal: `nano job.sh`). Example:

```
#!/bin/bash
#SBATCH --job-name=my-first-job     # any name you like
#SBATCH --account=<account>         # your project's account
#SBATCH --partition=cpu             # which computers
#SBATCH --time=01:00:00             # max run time, hours:minutes:seconds
#SBATCH --ntasks=1                  # run one program
#SBATCH --cpus-per-task=4           # CPU cores for it
#SBATCH --mem=8G                    # memory (per node)
#SBATCH --output=%x-%j.out          # output file: name-jobID.out

module purge                        # start with a clean software setup
module load <module>                # load the software you need

python my_script.py                 # your program
```

Find the software you need with `module avail`; `(D)` marks the default version.

![module avail lists the installed software.](../images/term_module_avail.png)

**Step 2: submit it.**

```
sbatch job.sh
```

![Slurm answers with the job ID.](../images/term_sbatch.png)

**Step 3: watch it.**

```
squeue --me
```

The `ST` column shows `PD` (waiting) or `R` (running). When the job is gone from the list, it has finished. You can also watch and cancel jobs in Open OnDemand under **Jobs → Active Jobs**.

![squeue --me: the job is running (ST = R).](../images/term_squeue_running.png)

**Step 4: read the result.** Open `my-first-job-<jobID>.out` in the same folder. Everything your program printed, including error messages, is there. The file fills up while the job runs, so `tail -f <file>.out` shows progress live.

![The output file of the finished job.](../images/term_job_out.png)

**Before the big run:** ask only for what your program really uses (more cores do not make most programs faster, and you pay for everything you reserve), and start with a short test: small `--time`, small input.

**Good to know:**

- A job starts in the folder where you ran `sbatch`.
- `--mem` is per node (per computer), not for the whole job.
- Put `module purge` at the top of the script, so the job does not depend on what you had loaded when you submitted it.
- Email notifications (`--mail-type`) are not set up on Rudens.

## 6. Cost and budget

Every project has a budget in **Core H** (core hours). The same prices apply to everyone in the project.

| You use | For | Cost | EUR (RTU) | EUR (non-RTU) |
|---|---|---|---|---|
| 1 CPU core | 1 hour | **1 Core H** | **0.015** | **0.019** |
| 1 GPU | 1 hour | **12 Core H** | **0.18** | **0.228** |

Current prices: <https://hpc.rtu.lv/hpc/pakalpojumi/cenas/>.

**How a job is charged:** what you *reserved* × how long the job *actually ran*. A job that asks for 10 hours but finishes in 2 pays for 2. Cores you reserved but did not use are still paid for. Each core comes with a fixed amount of memory; asking for more memory counts as more cores.

**Examples:**

| Job | Calculation | Cost | EUR (RTU) | EUR (non-RTU) |
|---|---|---|---|---|
| 1 core for 10 hours | 1 × 10 | 10 Core H | 0.15 | 0.19 |
| 16 cores for 24 hours | 16 × 24 | 384 Core H | 5.76 | 7.30 |
| 2 computers × 32 cores for 12 hours | 64 × 12 | 768 Core H | 11.52 | 14.59 |
| 1 GPU (+ 8 cores) for 5 hours | 1 × 12 × 5 + 8 × 5 | 100 Core H | 1.50 | 1.90 |
| OnDemand Desktop left open over a weekend, 4 cores | 4 × 60 | 240 Core H | 3.60 | 4.56 |

**Where to see your balance:** open your project in Waldur and click your Rudens resource. The box at the top right shows how much of the budget is used (in Core H). The **Usage** tab shows use by month for the whole project.

![Budget on the resource page: used / total.](../images/waldur_budget.png)

**[TODO: after the Waldur unit is renamed from CPU to Core H, retake the budget screenshot from a resource with usage, in light theme.]**

**[SCREENSHOT TO ADD: Usage tab of a project that has some usage (the chart is empty on a new project). Hide other projects' names.]**

**Need more Core H?** Your group leader asks HPC Centre staff at <hpc.support@rtu.lv>. Admins do not add Core H to individual users; the budget belongs to the project.

**How to spend less:**

- **Ask only for what your program uses.** Many programs use 1 core, no matter how many you reserve. Test with 1, 4 and 8 cores and compare the run times.
- **Use GPUs only if your program supports them.** A GPU hour costs as much as 12 core hours.
- **Close interactive sessions** (OnDemand Desktop, `srun --pty bash`) when you stop working. They cost Core H while they are open.
- **Test small first:** a short run with small input catches mistakes before they cost a full day of Core H.
- **Cancel jobs you no longer need:** `scancel <jobID>`, or the red delete button in **Jobs → Active Jobs**.

![Cancelling a job in Open OnDemand: Jobs → Active Jobs → delete button.](../images/ood_active_jobs_job.png)

## 7. Other ways to run

**Interactive job on a compute node.** Useful for testing or debugging. You get a terminal on a cluster computer that is reserved for you:

```
srun --account=<account> --partition=cpu --time=01:00:00 --cpus-per-task=4 --mem=8G --pty bash
```

Type `exit` when you are done. Until then your budget is being used.

**Job Composer** (Open OnDemand, **Jobs → Job Composer**) creates, edits and submits job scripts in the browser.

![Jobs → Job Composer: New Job, Edit Files, Submit.](../images/ood_job_composer.png)

**Desktop** (Open OnDemand, **Interactive Apps → Desktop**) starts a graphical desktop on a compute node. Enter your account, the number of hours and the queue (partition), then click **Launch**. Leave the email box unchecked: email notifications are not set up.

![Interactive Apps → Desktop.](../images/ood_desktop_form.png)

The same accounts, partitions and budget apply to all of these.

## 8. Everyday commands

| I want to… | Command |
|---|---|
| Submit a job | `sbatch job.sh` |
| See my jobs | `squeue --me` |
| See when a waiting job will probably start | `squeue --me --start` |
| See everything about one job | `scontrol show job <jobID>` |
| Cancel a job | `scancel <jobID>` |
| Cancel all my jobs | `scancel -u $USER` |
| See my finished jobs | `sacct -X --format=jobid,jobname,state,elapsed,exitcode` |
| See partitions and free computers | `sinfo` |
| Find software | `module avail` |
| See my accounts | `sacctmgr show assoc user=$USER` |

![scancel, then squeue --me (the job is gone) and sacct (state CANCELLED).](../images/term_scancel.png)

## 9. When something goes wrong

**My job has been waiting for a long time.** Run `squeue --me` and look at the last column, `NODELIST(REASON)`:

| You see | What it means | What to do |
|---|---|---|
| `Priority`, `Resources` | The cluster is busy; your job is in line. | Nothing; wait. |
| `Dependency` | It waits for another job you linked it to. | Nothing; wait. |
| A word with `Time`, `Wall` or `Max` in it | You asked for more than allowed (too long, too many cores or jobs). | Cancel it (`scancel <jobID>`), ask for less, submit again. |
| A word with `Grp`, `Billing` or `Minutes` in it | Your project's budget or limit is used up. | Ask your group leader; see section 6. |
| Anything else, or you are not sure | | Write to <hpc.support@rtu.lv> with your job ID. |

![A job waiting with reason AssocGrpMemMinutes: a project limit stops it from starting.](../images/term_squeue_pending.png)

**[TODO: AssocGrpMemMinutes appeared on a new project with 0 of 100,000 h used; check the Slurm limits that Waldur sets.]**

**My job finished but did not work.** Open its `.out` file first; the answer is usually in the last lines. Then check:

```
sacct -j <jobID> --format=jobid,state%15,exitcode,maxrss,elapsed
```

![sacct for a job that ran out of memory: state OUT_OF_MEMORY.](../images/term_sacct_failed.png)

| State | Meaning | Fix |
|---|---|---|
| `OUT_OF_MEMORY` | Needed more memory than you asked for. | Increase `--mem`. |
| `TIMEOUT` | Ran longer than `--time`. | Increase `--time`. |
| `FAILED` | Your program stopped with an error. | Read the `.out` file; often a wrong file path or a missing `module load`. |
| `CANCELLED` | You, or an admin, cancelled it. | If it was not you, ask support. |

**Still stuck?** Use the prompts in [Rudens: Getting help from AI](rudens-ai-prompts.md), or write to <hpc.support@rtu.lv> with your username, the job ID, the path to your script and its `.out` file. Never send passwords or private keys.

## 10. Example scripts

Each example shows only the lines that differ from the script in section 5; keep `--account`, `--partition`, `--time` and the rest.

**One program using many cores** (most R, MATLAB, Python with numpy, OpenMP programs):

```
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=16
export OMP_NUM_THREADS=$SLURM_CPUS_PER_TASK
python my_script.py
```

**MPI program on several computers:** start it with `srun`, not `mpirun`.

```
#SBATCH --nodes=2
#SBATCH --ntasks-per-node=32
module load <mpi-module>
srun ./my_mpi_program
```

**GPU job:** costs 12 Core H per GPU per hour, so use it only if your program really uses the GPU.

```
#SBATCH --partition=gpu
#SBATCH --gres=gpu:1
#SBATCH --cpus-per-task=8
python train.py
```

**Same script for many input files (job array):** each copy gets its own number in `$SLURM_ARRAY_TASK_ID`.

```
#SBATCH --array=1-100%10            # 100 copies, at most 10 at the same time
#SBATCH --output=%x-%A_%a.out
python analyse.py input_${SLURM_ARRAY_TASK_ID}.csv
```

**Run job B only after job A finished successfully:**

```
jid=$(sbatch --parsable jobA.sh)
sbatch --dependency=afterok:$jid jobB.sh
```

## 11. Getting help

Write to <hpc.support@rtu.lv> with your username and, if it is about a job, the job ID, when:

- you can't sign in, or your account, project or username is missing;
- your project needs more Core H;
- software you need is not in `module avail`;
- something in section 9 points to the administrators, or you tried for a while and are stuck.

Never send passwords or private keys.
