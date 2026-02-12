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
download.
To do this, simply start the pipeline on the software node with no arguments,
and allow it to proceed until it fails due to input parameters being missing.

```
nextflow run nf-core/mag
```

### Download pipeline and containers
Next, we can download the pipeline scripts for offline use, using a tool
provided by nf-core/tools, which also fetches modules etc and makes some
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

### Download other required data

Some nf-core pipelines will try to remotely fetch other data. Many
pipelines will try to obtain reference sequences from iGenomes.

Our example pipeline `mag`, and many others, will attempt to fetch
information from iGenomes.
If it is unable to contact this service, the pipeline will fail.

To avoid this

*... finish instructions here ...*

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
--run_busco false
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