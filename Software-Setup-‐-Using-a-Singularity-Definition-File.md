## Software Setup - Using a Singularity Definition File

This guide provides step-by-step instructions for setting up software using a [Singularity Definition file](https://nbip-research-computing.atlassian.net/wiki/spaces/CIS/pages/5178339/Using+Singularity)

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

**3. Navigate to the /tmp Directory**  
To build the Singularity image, navigate to the `/tmp` directory on the software node:
```console
mkdir -p /tmp/$(whoami) && cd /tmp/$(whoami)
```

**4. Build the Singularity Image**  
Modify the software name (`tool`) and version (`1.2.3`) as needed, along with the appropriate paths (i.e, change `/path/to/testing` to `/ei/software/testing` if installing there).

```console
sudo singularity build tool-1.2.3.sif /point/to/your/singularity/tool-1.2.3.def
```

**5. Copy the Singularity Image to the Testing Directory**  
Move the built image to the `testing` (`user-installs`) location:

```console
mkdir -p /path/to/testing/tool/1.2.3/{src,x86_64/bin}
cp -a tool-1.2.3.sif /path/to/testing/tool/1.2.3/x86_64/
```

**6. Create a `singularity.exec` Wrapper**  
This wrapper allows execution of the software from the Singularity image.

```console
cd /path/to/testing/tool/1.2.3/x86_64/bin
cat > singularity.exec
#!/bin/bash
DIR=$(dirname "$(readlink -f "$0")")
img=tool-1.2.3.sif                              # ===> UPDATE here <=== #
script_name=$(basename "$0")

singularity exec "$DIR/../$img" "$script_name" "$@"
```

For GPU-enabled tools, add `--nv` to the above last line as shown below:
```console
singularity exec --nv "$DIR/../$img" "$script_name" "$@"
```


**7. Create Symbolic Links for Executables**  
If the software is installed under `/opt/software/conda_env/bin`, run:

```console
cd /path/to/testing/tool/1.2.3/x86_64/bin
for i in $(singularity exec ../tool-1.2.3.sif ls /opt/software/conda_env/bin | xargs); do ln -s singularity.exec ${i}; done
```

If the software is installed under `/opt/software/another_location/bin`, use:
```console
cd /path/to/testing/tool/1.2.3/x86_64/bin
for i in $(singularity exec ../tool-1.2.3.sif ls /opt/software/another_location/bin | xargs); do ln -s singularity.exec ${i}; done
```

You may see the following warning, which can be safely ignored. It appears because the `singularity exec` command is being run from the software node.
```console
WARNING: Not mounting current directory: user bind control is disabled by system administrator
```

**8. Create a Source Wrapper**  
To enable the software environment, create a source script and include a brief usage guide. Optionally, provide additional notes, such as details about a database if it is installed as part of the software setup.
```console
cd /path/to/testing/bin

$ cat > tool-1.2.3
#!/bin/bash
software="/path/to/testing/tool/1.2.3"         # ===> UPDATE here <=== #
echo "Sourcing ${software}"
echo "Usage:"
echo "  tool -help"
export PATH="${software}/x86_64/bin:$PATH"
echo 
echo "Note: Additional notes, for example, database path /path/to/testing/tool/1.2.3/x86_64/database"
echo
```

Test sourcing the wrapper from a new terminal

```console
$ which tool-1.2.3
/path/to/testing/bin/tool-1.2.3

$ source tool-1.2.3
Sourcing /path/to/testing/tool/1.2.3
Usage:
  tool -help

Note: Additional notes, for example, database path /path/to/testing/tool/1.2.3/x86_64/database
```

**9. Copy the Singularity Definition File**  
Store the original Singularity definition file in the src folder:
```console
cd /path/to/testing/tool/1.2.3/src && cp -a /point/to/your/singularity/tool-1.2.3.def .
```

That’s it! Your software should now be successfully set up using the Singularity Definition file. 🚀