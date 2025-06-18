How to create a custom conda for installing software or software development (Worked Example)

This guide provides step-by-step instructions for setting up software using a conda environment, which is not linked to your HOME folder but can be used for any software development

I will be using Miniforge to show this example. More on why use miniforge please see here - [What’s the difference between Anaconda, conda, Miniconda, mamba, Mambaforge, micromamba?](https://bioconda.github.io/faqs.html#what-s-the-difference-between-anaconda-conda-miniconda-mamba-mambaforge-micromamba)

***


**1. Log into the HPC Head Node**  
From your workstation, log into the HPC head node:

```console
ssh $(whoami)@hpc.nbi.ac.uk
```

**2. Connect to the Software Node**  
From the HPC head node, connect to the software node by typing either `software` or `ssh software23`. If prompted, enter your password.

```console
software
```

**3. Install miniforge**  
The worked example is installed in the `/ei/software/testing/` tree:

Create a base location for the installation of the miniforge package
```console
install_base=/ei/software/testing/python_miniforge/25.3.0-3_py3.12_example
```

Install miniforge
```console
# create the directory and change to that directory
mkdir -p ${install_base}/src
cd ${install_base}/src

# Download miniforge for Linux and install it to the base (~3 minutes)
wget -c https://github.com/conda-forge/miniforge/releases/latest/download/Miniforge3-Linux-x86_64.sh
bash Miniforge3-Linux-x86_64.sh -b -p ${install_base}/x86_64
```


**4. Build the Singularity Image**  
Modify the software name (`tool`) and version (`1.2.3`) as needed, along with the appropriate paths (i.e, change `/path/to/testing` to `/ei/software/testing` if installing there).

```console
sudo singularity build tool-1.2.3.sif /point/to/your/singularity/tool-1.2.3.def
```

**5. Copy the Singularity Image to the Testing Directory**  

**5. Copy the Singularity Image to the Testing Directory**  

Activate conda base environment

/ei/software/testing/python_miniforge/25.3.0-3_py3.12_example/src
[kaithakg@EI-HPC src]$ eval "$(${install_base}/x86_64/bin/conda shell.bash hook)"
(base) [kaithakg@EI-HPC src]$


/ei/software/testing/python_miniforge/25.3.0-3_py3.12_example/src
(base) [kaithakg@EI-HPC src]$ which mamba
/ei/software/testing/python_miniforge/25.3.0-3_py3.12_example/x86_64/bin/mamba


${install_base}/src
(base) [kaithakg@EI-HPC src]$ whereis conda
conda: ${install_base}/x86_64/bin/conda ${install_base}/x86_64/condabin/conda



[

  # Update Conda and install Mamba into base env
  conda update -y conda
  conda install -y -n base -c conda-forge mamba

]


# Wednesday, 18 June 2025, 02:01PM


/ei/software/testing/python_miniforge/25.3.0-3_py3.12_example/src
(base) [kaithakg@EI-HPC src]$ conda info

     active environment : base
    active env location : /ei/software/testing/python_miniforge/25.3.0-3_py3.12_example/x86_64
            shell level : 1
       user config file : /hpc-home/kaithakg/.condarc
 populated config files : /ei/software/testing/python_miniforge/25.3.0-3_py3.12_example/x86_64/.condarc
          conda version : 25.3.0
    conda-build version : not installed
         python version : 3.12.10.final.0
                 solver : libmamba (default)
       virtual packages : __archspec=1=icelake
                          __conda=25.3.0=0
                          __glibc=2.34=0
                          __linux=5.14.0=0
                          __unix=0=0
       base environment : /ei/software/testing/python_miniforge/25.3.0-3_py3.12_example/x86_64  (writable)
      conda av data dir : /ei/software/testing/python_miniforge/25.3.0-3_py3.12_example/x86_64/etc/conda
  conda av metadata url : None
           channel URLs : https://conda.anaconda.org/conda-forge/linux-64
                          https://conda.anaconda.org/conda-forge/noarch
          package cache : /ei/software/testing/python_miniforge/25.3.0-3_py3.12_example/x86_64/pkgs
                          /hpc-home/kaithakg/.conda/pkgs
       envs directories : /ei/software/testing/python_miniforge/25.3.0-3_py3.12_example/x86_64/envs
                          /hpc-home/kaithakg/.conda/envs
               platform : linux-64
             user-agent : conda/25.3.0 requests/2.32.3 CPython/3.12.10 Linux/5.14.0-503.26.1.el9_5.x86_64 almalinux/9.6 glibc/2.34 solver/libmamba conda-libmamba-solver/25.3.0 libmambapy/2.1.1
                UID:GID : 9404:3658
             netrc file : None
           offline mode : False


           offline mode : False



/ei/software/testing/python_miniforge/25.3.0-3_py3.12_example/src
(base) [kaithakg@EI-HPC src]$ cat /hpc-home/kaithakg/.condarc
cat: /hpc-home/kaithakg/.condarc: No such file or directory



/ei/software/testing/python_miniforge/25.3.0-3_py3.12_example/src
(base) [kaithakg@EI-HPC src]$ conda config --show channels
channels:
  - conda-forge


/ei/software/testing/python_miniforge/25.3.0-3_py3.12_example/src
(base) [kaithakg@EI-HPC src]$ cat ${install_base}/x86_64/.condarc
channels:
  - conda-forge


- you can add others - nvidia and pytorch

(base) [kaithakg@EI-HPC src]$ conda config -p ${install_base}/x86_64 --add channels bioconda
(base) [kaithakg@EI-HPC src]$ cat ${install_base}/x86_64/.condarc
channels:
  - bioconda
  - conda-forge




/ei/software/testing/python_miniforge/25.3.0-3_py3.12_example/src
(base) [kaithakg@EI-HPC src]$ conda config --show channels
channels:
  - bioconda
  - conda-forge



- now we need to add the 


Prefix - https://prefix.dev/, the organisation behind the Pixi package manager - More about that can be found in the RC Documentation here - https://nbip-research-computing.atlassian.net/wiki/spaces/CIS/pages/500563971/IMPORTANT+Suspension+of+Anaconda+Channels#Workarounds


- Before adding channel_alias

/ei/software/testing/python_miniforge/25.3.0-3_py3.12_example/src
(base) [kaithakg@EI-HPC src]$ conda config --show-sources
==> /ei/software/testing/python_miniforge/25.3.0-3_py3.12_example/x86_64/.condarc <==
channels:
  - bioconda
  - conda-forge


- Add channel_alias

/ei/software/testing/python_miniforge/25.3.0-3_py3.12_example/src
(base) [kaithakg@EI-HPC src]$ vim ${install_base}/x86_64/.condarc
(base) [kaithakg@EI-HPC src]$ cat ${install_base}/x86_64/.condarc
channels:
  - bioconda
  - conda-forge
channel_alias:
  https://repo.prefix.dev


- After adding channel_alias

/ei/software/testing/python_miniforge/25.3.0-3_py3.12_example/src
(base) [kaithakg@EI-HPC src]$ conda config --show-sources
==> /ei/software/testing/python_miniforge/25.3.0-3_py3.12_example/x86_64/.condarc <==
channel_alias: https://repo.prefix.dev
channels:
  - bioconda
  - conda-forge



/ei/software/testing/python_miniforge/25.3.0-3_py3.12_example/src
(base) [kaithakg@EI-HPC src]$ conda info

     active environment : base
    active env location : /ei/software/testing/python_miniforge/25.3.0-3_py3.12_example/x86_64
            shell level : 1
       user config file : /hpc-home/kaithakg/.condarc
 populated config files : /ei/software/testing/python_miniforge/25.3.0-3_py3.12_example/x86_64/.condarc
          conda version : 25.3.0
    conda-build version : not installed
         python version : 3.12.10.final.0
                 solver : libmamba (default)
       virtual packages : __archspec=1=icelake
                          __conda=25.3.0=0
                          __glibc=2.34=0
                          __linux=5.14.0=0
                          __unix=0=0
       base environment : /ei/software/testing/python_miniforge/25.3.0-3_py3.12_example/x86_64  (writable)
      conda av data dir : /ei/software/testing/python_miniforge/25.3.0-3_py3.12_example/x86_64/etc/conda
  conda av metadata url : None
           channel URLs : https://repo.prefix.dev/bioconda/linux-64
                          https://repo.prefix.dev/bioconda/noarch
                          https://repo.prefix.dev/conda-forge/linux-64
                          https://repo.prefix.dev/conda-forge/noarch
          package cache : /ei/software/testing/python_miniforge/25.3.0-3_py3.12_example/x86_64/pkgs
                          /hpc-home/kaithakg/.conda/pkgs
       envs directories : /ei/software/testing/python_miniforge/25.3.0-3_py3.12_example/x86_64/envs
                          /hpc-home/kaithakg/.conda/envs
               platform : linux-64
             user-agent : conda/25.3.0 requests/2.32.3 CPython/3.12.10 Linux/5.14.0-503.26.1.el9_5.x86_64 almalinux/9.6 glibc/2.34 solver/libmamba conda-libmamba-solver/25.3.0 libmambapy/2.1.1
                UID:GID : 9404:3658
             netrc file : None
           offline mode : False









# Wednesday, 18 June 2025, 02:13PM

- Lets just install some packages

/ei/software/testing/python_miniforge/25.3.0-3_py3.12_example/src
(base) [kaithakg@EI-HPC src]$ which mamba
/ei/software/testing/python_miniforge/25.3.0-3_py3.12_example/x86_64/bin/mamba
(base) [kaithakg@EI-HPC src]$ timeformat mamba install -y git tabulate numpy pandas


Pinned packages:
  - python 3.12.*


Transaction finished

        Command being timed: "mamba install -y git poetry bumpversion tabulate numpy pandas tqdm intervaltree matplotlib seaborn biopython pysam umap-learn scikit-learn scipy statsmodels pyhmmer requests CPAT python-ternary"
        User time (seconds): 42.76
        System time (seconds):36.45
        Elapsed (wall clock) time (h:mm:ss or m:ss): 5:06.20
        Percent of CPU this job got: 25%
        Maximum resident set size (kbytes): 1245216
        Exit status: 0


${install_base}/src
(base) [kaithakg@EI-HPC src]$ which python pip git poetry bumpversion tabulate numpy pandas tqdm intervaltree matplotlib seaborn biopython pysam umap-learn scikit-learn scipy statsmodels pyhmmer requests CPAT python-ternary
${install_base}/x86_64/bin/python
${install_base}/x86_64/bin/pip
${install_base}/x86_64/bin/git
${install_base}/x86_64/bin/poetry






# Tuesday, 17 June 2025, 10:10AM

- create wrapper

cd /ei/software/testing/bin
 
- add the DRMAA_LIBRARY_PATH to the wrapper


/ei/software/testing/bin
(base) [kaithakg@EI-HPC bin]$ cat > python_miniforge-25.3.0-3_py3.12_example
#!/bin/bash
tool="python_miniforge/25.3.0-3_py3.12_example"
location="/ei/software/testing"
echo "${tool} is sourced from ${location} location"
export PATH="${location}/${tool}/x86_64/bin:$PATH"