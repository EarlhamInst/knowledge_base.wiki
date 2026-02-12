# Introduction
[Nextflow](https://www.nextflow.io/) is a workflow manager, which can 
coordinate running a series of processes in a pipeline, either locally
or on HPCs or distributed computing systems.

[nf-core](https://nf-co.re/) is a community organisation which aims to
create and maintain best practice bioinformatics pipelines for common 
tasks, implemented in Nextflow.

General training on Nextflow is available from both the 
[Nextflow](https://training.nextflow.io/2.1/) and nf-core sites.

This document will cover installing Nextflow and running an nf-core
pipeline, as well as configuring and running non nf-core Nextflow 
pipelines on the NBI HPC.

# Installation
The simplest way to install Nextflow is currently through conda.
On the software node, to create an environment and install
nextflow in it:

```
micromamba create --name nextflow nextflow
# For micromamba substitute your choice of conda flavour
```

# Running nf-core pipelines

## Problem
There are two main obstacles to running nf-core pipelines on the NBI HPC

* They assume compute nodes have quite unrestricted internet access
* Configuration is needed to define which partitions to run processes on

This guide shows how to overcome some of these obstacles, using the
[nf-core/mag](https://nf-co.re/mag/) pipeline as an example.

## Example Data
We will attempt to assemble and bin two samples of paired-end short read
data. 

<details>
<summary>
Batch script to download example data
</summary>

```
#!/bin/bash
#SBATCH -p nbi-download
#SBATCH -c 1
#SBATCH --mem 4000
#SBATCH -J data_download
#SBATCH -e data_download.err
#SBATCH -o data_download.out

# Download nf-core/mag pipeline
wget -nc ftp://ftp.sra.ebi.ac.uk/vol1/fastq/ERR154/026/ERR15463326/ERR15463326_2.fastq.gz
wget -nc ftp://ftp.sra.ebi.ac.uk/vol1/fastq/ERR154/024/ERR15467224/ERR15467224_1.fastq.gz
wget -nc ftp://ftp.sra.ebi.ac.uk/vol1/fastq/ERR154/026/ERR15463326/ERR15463326_1.fastq.gz
wget -nc ftp://ftp.sra.ebi.ac.uk/vol1/fastq/ERR154/024/ERR15467224/ERR15467224_2.fastq.gz
```

</details>

## Databases
Many pipelines require specific, often very large databases.
While the nextflow processes will often attempt to automatically download them.
It is unlikely to succeed on the NBI HPC due to limited internet access, and 
besides it is probably more efficient to download these ahead of time, and store
them somewhere central so they can be easily reused between runs.
Which databases are required should be listed in the 
[Usage](https://nf-co.re/mag/5.3.0/docs/usage/#databases) section of the
pipeline documentation. 

In the case of the nf-core/mag pipeline, we will use the GTDB database 
(for bin taxonomy in the *Bin taxonomic classification* step) and the
CheckM2 database (for quality in the *Bin quality evaluation*).

We have these already downloaded, and will provide their paths as an
argument to the pipeline when running it.

## Lack of Internet Access
[nf-core/tools](https://nf-co.re/docs/nf-core-tools/pipelines/download) 
offers a utility that will download a pipeline for offline use, including
downloading any required container images.

### Install nf-core/tools
Follow [these instructions](https://nf-co.re/docs/nf-core-tools/installation)
to install nf-core/tools using conda/mamba/micromamba.

While this sort of falls under the umbrella of software installation, given
the size being downloaded, we should instead do this using the nbi-download
partition.

*Note: These instructions were written for nf-core/tools v2.14.1.
The equivalent command in >v3 is `nf-core pipelines download`.*

### Download plugins
Many nf-core pipeline use some nextflow plugins, which will need to be
downloaded.
To do this, start the pipeline on the software node with no arguments,
and allow it to proceed until it fails due to input parameters being missing.

```
nextflow run nf-core/mag
```

### Download pipeline and containers
Next, we can download the pipeline scripts for offline use, using a tool
provided by nf-core/tools, which also fetches modules and makes some
changes to the configurations.
This batch script will attempt to download the nf-core/mag pipeline 
for offline use.

Some commentary on the arguments:

* `NXF_SINGULARITY_CACHEDIR` is a directory which nf-core tools will check
to see if a container to be downloaded already exists.
You should change it to an appropriate location for your group.
* `-r` specifies the release of the pipeline to download
* `--output-dir` is the location to download the pipeline too.
* `-d` downloads institutional configurations. NBI doesn't have one, but
if not specified the script will pause and ask for user input.
* `--compress` specifies the compression to use for download content, to make
transferring to an execution environment more efficient. We will not be
moving the files, so do not need to compress (which is costly with singularity
images).
* `--parallel-downloads` is set to 4 as nbi-download jobs can have up to 4
cores.

```
#SBATCH -p nbi-download
#SBATCH -c 4
#SBATCH --mem 4000
#SBATCH -J nfcore_download
#SBATCH -e nfcore_download.err
#SBATCH -o nfcore_download.out

# Download nf-core/mag pipeline
export NXF_SINGULARITY_CACHEDIR="/hpc-home/kam24goz/grp_dirs/fh_anthony/scratch/nfcore_singularity"
nf-core download mag \
-r 5.3.0 \
--outdir /hpc-home/kam24goz/grp_dirs/fh_anthony/scratch/nfcore_mag \
--container-system singularity \
--container-cache-utilisation amend \
-d \
--compress none \
--parallel-downloads 4
```

This should download all the required containers for the pipeline.
However when trying to run a pipeline, you may run into errors
caused by a container which was missed.
Instruction on manually downloading these containers are covered
in the "Troubleshooting" section.
 
### Download other required data

Some nf-core pipelines will try to remotely fetch other data. 

Our example pipeline `mag`, and many others, will attempt to fetch
information from iGenomes.
If it is unable to contact this service, the pipeline will fail.

To avoid this, we can define a local iGenomes store which 
the pipeline will refer to.
Create a directory to be you iGenomes base:

```
mkdir /hpc-home/kam24goz/grp_dirs/fh_anthony/scratch/igenomes_base
```

We will provide this location to the pipeline as a parameter later on.

### Configure for EI partitions

We need to put together a YAML file defining resource limits, and which
partitions to submit different processes to.
This is partially documented by
[nf-core here](https://nf-co.re/docs/usage/getting_started/configuration#custom-configuration-files),
with additional documentation on the format of configs available in the
nextflow documentation.
Below is a configuration to decided between partitions based on job length,
and some specific settings for jobs labelled as using GPU.

```
// Adapted from the Uni. Tubingen config
params {
    // This defines some nf-core specific parameters
    // The maximum memory and cpus allowed when retrying failed jobs
    max_memory                 = 1.TB
    max_cpus                   = 64
}

// Perform work directory cleanup after a successful run
cleanup = true

process {
    resourceLimits = [
        memory: 4.TB,
        cpus: 256
    ]
    executor       = 'slurm'
    // This determines queue size based on time
    queue          = { task.time <= 12.h ? 'ei-short' : task.time <= 48.h ? 'ei-medium' : 'ei-long' }
    maxRetries     = 2

    // Settings for processes labelled as using GPU
    withLabel: 'process_gpu' {
        queue           ='ei-gpu'
        clusterOptions  = '--gres=gpu:1'
    }
}

executor {
    // Maximum number of jobs to allow to be in the queue at once
    queueSize = 150
}

singularity {
    enabled    = true
}

profiles {
    // Profile to deactivate automatic cleanup of work directory after a successful run. Overwrites cleanup option.
    debug {
        cleanup = false
    }
}
```

Save this to `nextflow.config` in the directory you plan to run your
analysis in, and edit as you like, but these should be sensible defaults.
You can reuse this configuration between pipelines.

### Run pipeline

Now that we have downloaded the databases, the pipeline, and containers, as
well as creating a suitable `nextflow/config`, we can run the pipeline.

In the analysis directory (with the `nextflow.config`) submit this bash
script from an environment with nextflow installed.
This will run the nextflow process, which coordinates submitting and
monitoring jobs, on the ei-long partition.

This database paths in this script are those used in our group, you may need
to change them if you downloaded the databases yourself, or to use a different
shared one.

```
#!/bin/bash
#SBATCH -p ei-long
#SBATCH -c 2
#SBATCH --mem 4000
#SBATCH -J nfcore_mag_head
#SBATCH -e nfcore_mag_head.err
#SBATCH -o nfcore_mag_head.out

# This environmental variable stops Nextflow looking for updates,
# which can take a lot of time before failing when offline
export NXF_OFFLINE="true"

# Nextflow needs to know where we store the singularity containers.
export NXF_SINGULARITY_CACHEDIR="/hpc-home/kam24goz/grp_dirs/fh_anthony/scratch/nfcore_singularity"

nextflow run /hpc-home/kam24goz/grp_dirs/fh_anthony/scratch/nfcore_mag \
-with-report \
--input sample.csv \
--outdir results \
--gtdb_db /qib/platforms/Informatics/transfer/outgoing/qib_databases/GTDB/release226 \
--skip_prodigal \
--skip_prokka \
--skip_metaeuk \
--semibin_environment human_gut \
--run_checkm2 \
--checkm2_db /ei/projects/8/88e80936-2a5d-4f4a-afab-6f74b374c765/data/cloudpool/DB/checkm2/CheckM2_database/uniref100.KO.1.dmnd \
--igenomes_base igenomes \
--run_busco false

# igenomes_base points to an empty directory currently, the pipeline will
# refuse to launch otherwise :)
```

### Troubleshooting

#### Container is missing and could not be pulled

Sometimes `nf-core download` will miss a downloading a container which
is required for the pipeline, resulting in errors from being unable
to fetch it from a registry.

<details>
<summary>
An example error caused by a missing container
</summary>

```Pulling Singularity image https://community-cr-prod.seqera.io/docker/registry/v2/blobs/sha256/52/527b18847a97451091dba07a886b24f17f742a861f9f6c9a6bfb79d4f1f3bf9d/data [cac
he /hpc-home/kam24goz/grp_dirs/fh_anthony/scratch/nfcore_singularity/community-cr-prod.seqera.io-docker-registry-v2-blobs-sha256-52-527b18847a97451091dba07a886b24f17f742a8
61f9f6c9a6bfb79d4f1f3bf9d-data.img]
-[nf-core/mag] Pipeline completed with errors-
WARN: Killing running tasks (2)
ERROR ~ Error executing process > 'NFCORE_MAG:MAG:SHORTREAD_PREPROCESSING:FASTP (2)'

Caused by:
  Failed to pull singularity image
    command: singularity pull  --name community-cr-prod.seqera.io-docker-registry-v2-blobs-sha256-52-527b18847a97451091dba07a886b24f17f742a861f9f6c9a6bfb79d4f1f3bf9d-data.
img.pulling.1770904313396 https://community-cr-prod.seqera.io/docker/registry/v2/blobs/sha256/52/527b18847a97451091dba07a886b24f17f742a861f9f6c9a6bfb79d4f1f3bf9d/data > /d
ev/null
    status : 255
    hint   : Try and increase singularity.pullTimeout in the config (current is "20m")
    message:
      WARNING: Cache disabled - cache location /hpc-home/kam24goz/.singularity is not writable.
      FATAL:   Error making http request: Head "https://community-cr-prod.seqera.io/docker/registry/v2/blobs/sha256/52/527b18847a97451091dba07a886b24f17f742a861f9f6c9a6bfb
79d4f1f3bf9d/data": dial tcp 104.21.13.25:443: i/o timeout



 -- Check '.nextflow.log' file for details
ERROR ~ Pipeline failed. Please refer to troubleshooting docs: https://nf-co.re/docs/usage/troubleshooting

 -- Check '.nextflow.log' file for details
WARN: Failed to render execution report -- see the log file for details
WARN: Failed to render execution timeline -- see the log file for details
```
</details>

Although it is frustrating to do, we can manually download this to the singularity cache.
In the error we can see the command nextflow was trying to run, and can take this
and run it on the software node:

```
cd $NXF_SINGULARITY_CACHEDIR
singularity pull  --name community-cr-prod.seqera.io-docker-registry-v2-blobs-sha256-52-527b18847a97451091dba07a886b24f17f742a861f9f6c9a6bfb79d4f1f3bf9d-data.img.pulling.1770904313396 https://community-cr-prod.seqera.io/docker/registry/v2/blobs/sha256/52/527b18847a97451091dba07a886b24f17f742a861f9f6c9a6bfb79d4f1f3bf9d/data > /dev/null
# The name needs amending to remove ".pulling.***"
mv community-cr-prod.seqera.io-docker-registry-v2-blobs-sha256-52-527b18847a97451091dba07a886b24f17f742a861f9f6c9a6bfb79d4f1f3bf9d-data.img.pulling.1770904313396 community-cr-prod.seqera.io-docker-registry-v2-blobs-sha256-52-527b18847a97451091dba07a886b24f17f742a861f9f6c9a6bfb79d4f1f3bf9d-data.img
```

## Non nf-core Pipelines
The steps needed to run non nf-core pipelines offline will vary, as they
way the function can vary quite significantly.
In general, you will need to consider
* Execution environments
* Databases
* **Pipeline files** - Perhaps the simplest step. To make a pipeline which
is on GitHub available to run offline in nextflow, you can simply run
`nextflow pull apduncan/cvanmf` on the `software` node.
You can then run `nextflow run apduncan/cvanmf` on compute nodes as usual.

*... expand ...*