
# Modular SLURM Job Submission with Shell Scripts

## Introduction

This guide explains how to modularize your tasks into separate shell scripts and wrap them inside a SLURM job submission script. This approach allows for easier testing, development, and resource management while utilizing SLURM for job scheduling. 

## Steps to Follow

### 1. Create Normal Shell Scripts

First, create individual shell scripts that contain separate tasks you wish to run. These scripts can handle actions such as setting up environments, installing dependencies, or running Python scripts.

#### Example: task1.sh

```bash
#!/bin/bash
# A shell script for setting up an environment

echo "Running Task 1: Setting up environment..."
python3 -m venv myenv
source myenv/bin/activate
pip install --upgrade pip
```

#### Example: task2.sh

```bash
#!/bin/bash
# A shell script for running a Python script

echo "Running Task 2: Executing Python script..."
python script.py
```

### 2. Create a SLURM Job Submission Script

Now, create a SLURM job script that will execute the shell scripts sequentially. 

#### Example: slurm_job.sh

```bash
#!/bin/bash
#SBATCH --job-name=my_job         # Job name
#SBATCH --output=output.log       # Output log file
#SBATCH --error=error.log         # Error log file
#SBATCH --time=01:00:00           # Job time limit (1 hour)
#SBATCH --cpus-per-task=4         # Number of CPU cores
#SBATCH --mem=8G                  # Memory per node
#SBATCH --partition=normal        # Partition name
#SBATCH --mail-user=your_email@example.com  # Email for notifications
#SBATCH --mail-type=BEGIN,END,FAIL           # When to email

# Load necessary modules
module load python/3.8

# Task 1: Run the first shell script
./task1.sh

# Task 2: Run the second shell script
./task2.sh

echo "SLURM job completed."
```

### 3. Making the Scripts Executable

Make sure that all the scripts are executable before submitting the SLURM job. This can be done using the following command:

```bash
chmod +x task1.sh task2.sh slurm_job.sh
```

### 4. Test the Shell Scripts (Optional)

It's a good idea to test each shell script individually to ensure they work as expected before submitting them as a SLURM job. You can test them by running the following commands:

```bash
./task1.sh
./task2.sh
```

### 5. Submit the SLURM Job

Once the scripts have been tested, submit the SLURM job using the `sbatch` command:

```bash
sbatch slurm_job.sh
```

### 6. Customization

#### Adding More Tasks

If you have more tasks, you can create additional task scripts and include them in your SLURM job script:

```bash
./task3.sh
./task4.sh
```

#### Resource Management

Modify the `#SBATCH` directives in the SLURM script to request the appropriate resources based on your tasks. For instance, to request a GPU:

```bash
#SBATCH --gres=gpu:1  # Requesting 1 GPU
```

## SLURM Job Scheduling Templates

These templates will help you quickly set up common types of SLURM jobs.

### 1. Basic SLURM Job Template

This template is for general-purpose jobs.

```bash
#!/bin/bash
#SBATCH --job-name=basic_job           # Job name
#SBATCH --output=output.log            # Output log file
#SBATCH --error=error.log              # Error log file
#SBATCH --time=01:00:00                # Job time limit (1 hour)
#SBATCH --cpus-per-task=1              # Number of CPU cores
#SBATCH --mem=4G                       # Memory per node
#SBATCH --partition=normal             # Partition name
#SBATCH --mail-user=your_email@example.com  # Email notifications
#SBATCH --mail-type=BEGIN,END,FAIL     # When to send notifications

# Load necessary modules
module load python/3.8

# Run your task
./run_task.sh

echo "Job completed successfully."
```

### 2. GPU Job Template

This template is designed for jobs that require GPU resources.

```bash
#!/bin/bash
#SBATCH --job-name=gpu_job              # Job name
#SBATCH --output=gpu_output.log         # Output log file
#SBATCH --error=gpu_error.log           # Error log file
#SBATCH --time=02:00:00                 # Job time limit (2 hours)
#SBATCH --cpus-per-task=4               # Number of CPU cores
#SBATCH --gres=gpu:1                    # Request 1 GPU
#SBATCH --mem=16G                       # Memory per node
#SBATCH --partition=gpu                 # Partition name
#SBATCH --mail-user=your_email@example.com  # Email notifications
#SBATCH --mail-type=BEGIN,END,FAIL      # When to send notifications

# Load necessary modules
module load python/3.8

# Run your GPU-based task
python gpu_script.py

echo "GPU Job completed."
```

## Conclusion

By modularizing tasks into separate shell scripts and wrapping them in a SLURM job submission script, you can efficiently test and manage resources for complex workflows. This approach also makes your scripts reusable and easier to maintain.

If you need further customization or help with SLURM jobs, refer to the [SLURM documentation](https://slurm.schedmd.com/documentation.html) or explore [Bash scripting basics](https://tldp.org/HOWTO/Bash-Prog-Intro-HOWTO.html).
