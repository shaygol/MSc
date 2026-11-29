---
name: bgu-ece-hpc
description: >-
  Comprehensive guide and automation runbook for the Ben-Gurion University ECE-HPC
  cluster (ece-hpc.bgu.ac.il). Use whenever the user asks to configure SSH access,
  sync code, run interactive or SLURM batch GPU jobs inside Apptainer, manage the
  3-tier TrueNAS/Scratch storage layout, inspect quotas, or debug runs on BGU ECE-HPC.
---

# BGU ECE-HPC Cluster Skill (`ece-hpc.bgu.ac.il`)

Portal: `https://ece-hpc.bgu.ac.il` (Interactive Apps: JupyterLab, VS Code, PyCharm, MATLAB; Batch UI: `Jobs -> Job Composer`).

---

## 1. Non-Interactive SSH Connection Workflow

When operating remotely from the agent, never prompt for interactive passwords inside `run_command`. Use a configured SSH host alias `bgu-hpc`.

### Pre-Flight Check
Run this first before any remote operation:
```bash
ssh -o BatchMode=yes -o ConnectTimeout=5 bgu-hpc "echo connected && du -sh ~"
```

### If Pre-Flight Fails (One-Time User Setup)
Guide the user through these 3 steps (do not transmit passwords through the agent):
1. **Generate an SSH key** (if `~/.ssh/id_ed25519.pub` does not exist):
   ```bash
   ssh-keygen -t ed25519 -f ~/.ssh/id_ed25519
   ```
2. **Add the `bgu-hpc` alias** to `~/.ssh/config`:
   ```sshconfig
   Host bgu-hpc
       HostName ece-hpc.bgu.ac.il
       User <bgu_username>
       IdentityFile ~/.ssh/id_ed25519
       # On Linux/macOS, optional connection multiplexing:
       # ControlMaster auto
       # ControlPath ~/.ssh/cm-%r@%h:%p
       # ControlPersist 10m
   ```
3. **Install the public key on `ece-hpc.bgu.ac.il`**:
   - On Linux/macOS: `ssh-copy-id -i ~/.ssh/id_ed25519.pub <bgu_username>@ece-hpc.bgu.ac.il`
   - On Windows PowerShell:
     ```powershell
     Get-Content "$env:USERPROFILE\.ssh\id_ed25519.pub" | ssh <bgu_username>@ece-hpc.bgu.ac.il "mkdir -p ~/.ssh && chmod 700 ~/.ssh && cat >> ~/.ssh/authorized_keys && chmod 600 ~/.ssh/authorized_keys"
     ```
   - Or paste `~/.ssh/id_ed25519.pub` into `~/.ssh/authorized_keys` via the portal terminal at `https://ece-hpc.bgu.ac.il`.

---

## 2. Cluster Compute & Apptainer Rules

All compute jobs run inside an **Apptainer** container providing OS, CUDA/GPU drivers, base Python, PyTorch, and Conda.

- **Official PyTorch / CUDA Image:**
  `/truenas/sif_images/pytorch_cuda12.6_ngc_conda_vscode.sif`
- **Mandatory Batch Preamble:**
  ```bash
  set -e
  export PATH=/usr/bin:/bin:/usr/sbin:/sbin:$PATH
  ```
- **Mandatory Apptainer Flags:**
  Always invoke `/usr/bin/apptainer exec --nv` (enables NVIDIA GPU pass-through) and bind project/scratch paths with `--bind`:
  ```bash
  /usr/bin/apptainer exec --nv \
    --bind "$PROJECT_ROOT:/workspace" \
    --bind "$SCRATCH:/scratch_job" \
    /truenas/sif_images/pytorch_cuda12.6_ngc_conda_vscode.sif \
    python /workspace/src/train.py
  ```
- **Conda / Extra Packages:**
  Install runtime packages with `pip` or manage isolated environments with Conda inside the container. Because Conda environments grow to tens of GB and `/truenas/home/` has a strict per-user quota, store large or shared environments in project storage and symlink:
  ```bash
  mkdir -p /truenas/projects/<group>/envs
  ln -s /truenas/projects/<group>/envs ~/envs
  ```

---

## 3. Storage Layout Enforcement (Home vs. Projects vs. Scratch)

| Location | Path | Purpose | Backed Up | Quota |
|---|---|---|---|---|
| **Home** | `/truenas/home/$USER` | Source code, scripts, `environment.yml`, small configs/envs | Yes | Per-user |
| **Projects** | `/truenas/projects/<group>` | Raw datasets, shared weights, final checkpoints, large/shared Conda envs | Yes | Per-group |
| **Scratch** | `/scratch/$USER/$SLURM_JOB_ID` | Node-local fast I/O, staged datasets, in-progress checkpoints | **No** | None (node-local) |

### Critical Storage Rules
1. **NEVER store datasets, long job logs, or training checkpoints in `/truenas/home/$USER`.** Exceeding the home quota causes jobs to fail silently when writing files.
2. **Always stage into `/scratch/$USER/$SLURM_JOB_ID` and clean up on exit.** Scratch is local to the compute node (fastest I/O, avoids NFS bottlenecks), **NOT backed up**, and **NOT auto-cleaned** by SLURM. Leaving data in `/scratch` degrades the node for everyone.
3. **Standard SLURM Lifecycle Pattern:**
   ```bash
   SCRATCH=/scratch/$USER/$SLURM_JOB_ID
   mkdir -p "$SCRATCH/checkpoints"
   trap 'rm -rf "$SCRATCH"' EXIT

   # Stage dataset in
   cp /truenas/projects/<group>/data/dataset.tar "$SCRATCH/"
   tar -xf "$SCRATCH/dataset.tar" -C "$SCRATCH/"

   # Run computation writing checkpoints to $SCRATCH/checkpoints
   /usr/bin/apptainer exec --nv \
     --bind "$PROJECT_ROOT:/workspace" \
     --bind "$SCRATCH:/scratch_job" \
     /truenas/sif_images/pytorch_cuda12.6_ngc_conda_vscode.sif \
     python /workspace/src/train.py --data_dir /scratch_job/dataset --checkpoint_dir /scratch_job/checkpoints

   # Copy final outputs to persistent /truenas/projects before trap deletes $SCRATCH
   mkdir -p "/truenas/projects/<group>/runs/$SLURM_JOB_ID"
   cp -r "$SCRATCH/checkpoints" "/truenas/projects/<group>/runs/$SLURM_JOB_ID/"
   ```

### Quota & Leak Inspection Commands
- Check Home usage: `ssh bgu-hpc "du -sh ~"`
- Check Project group quota: `ssh bgu-hpc "df -h /truenas/projects/"`
- Check Scratch usage (run inside an interactive job on that compute node): `du -sh /scratch/$USER/`
- Manual cleanup after a cancelled/crashed job on a node: `rm -rf /scratch/$USER/`

---

## 4. Automated Remote Operations Runbook

### Sync Code to Home
Prefer git pull on the cluster, or sync local changes excluding heavy artifacts:
```bash
# Option A: Git pull on cluster
ssh bgu-hpc "cd ~/face2voice && git pull"

# Option B: Rsync from local workspace (excludes data, checkpoints, venvs)
rsync -avz --exclude='.git' --exclude='data/' --exclude='checkpoints/' --exclude='.venv/' ./ bgu-hpc:~/face2voice/
```
> **Windows CRLF check:** Before running bash/SLURM scripts edited on Windows, ensure LF line endings (`sed -i 's/\r$//' scripts/job.slurm`).

### Submit & Monitor SLURM Batch Jobs
Available partitions shown in official examples: `shared`, `shared_a5000`. Standard single-GPU example allocation: `--gres=gpu:1 --cpus-per-task=40 --mem=100G`.

```bash
# Submit batch job
ssh bgu-hpc "cd ~/face2voice && sbatch scripts/job.slurm"

# Check job queue
ssh bgu-hpc "squeue --me"

# Inspect job logs
ssh bgu-hpc "cd ~/face2voice && tail -n 50 job_<job_id>.out job_<job_id>.err"

# Cancel a job
ssh bgu-hpc "scancel <job_id>"
```

### Interactive GPU Run via `srun`
```bash
ssh -t bgu-hpc "srun -p shared --gres=gpu:1 --cpus-per-task=40 --mem=100G \
  apptainer exec --nv \
  /truenas/sif_images/pytorch_cuda12.6_ngc_conda_vscode.sif \
  python /truenas/home/\$USER/face2voice/src/main.py"
```

### Verification Checklist
After submitting or modifying an HPC run, verify:
1. `squeue --me` shows the job `PENDING` or `RUNNING`.
2. `job_<id>.out` confirms CUDA is available inside Apptainer (`torch.cuda.is_available() == True`).
3. Outputs were copied to `/truenas/projects/<group>/runs/<id>/` and `du -sh ~` did not spike.
