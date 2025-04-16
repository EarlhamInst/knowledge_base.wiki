# ARRAYS - managing lots of jobs simply and efficiently 

SLURM arrays offer us a simple and effective way to submit and manage lots of jobs at once on the HPC. They have lots of advantages in terms of automated job scheduling and resource allocation by SLURM, but also for us users in tracking and tracing, or editing our jobs. Lots of documentation on using arrays exists both on Research Computing's resource pages https://nbip-research-computing.atlassian.net/wiki/spaces/CIS/pages/5177538/Job+Arrays and on the SLURM help pages https://slurm.schedmd.com/job_array.html. Rather than repeat all that here, the purpose of this wiki is to quickly help you make use of them with a worked example. Arrays are very similar to individual job submissions, with just a few key differences to note. 

## 1. Array job specification 
Specifying an array job involves simply adding a "--array=" line to your SLURM header. Each job in an array will use the memory, cores and time requested in the SLURM header, so it's good to think carefully about the resources you're requesting. For example, each of the 100 jobs in the array below will get 1 hour, 5GB and a single cpu (ie because we know each job in our example is single-threaded).
```
#!/bin/bash
#SBATCH -p ei-short
#SBATCH -t 0-01:00
#SBATCH --job-name=VarCall_ZIPINDEX
#SBATCH --cpus-per-task=1
#SBATCH --mem=5GB
#SBATCH --array=1-100
#SBATCH --mail-type=start,end,fail
#SBATCH --mail-user=name.surname@earlham.ac.uk
#SBATCH -o /ei/projects/X/XXXXXXX/data/src/logs/VarCall_ZIPINDEX_%N_%A.%a.OUT
#SBATCH -e /ei/projects/X/XXXXXXX/data/src/logs/VarCall_ZIPINDEX_%N_%A.%a.ERR
```
## 2. Setting array length
The "--array=" SLURM header indicates the number of jobs you will be running in parallel. Do note that SLURM will accept 0-base and 1-base intervals (1-10 would submit 10 jobs, 0-10 would submit 11), so be aware! It may be easiest to simply use 1-X. For example, to run 35 jobs:   

`#SBATCH --array=1-35`

You can also specify non-consecutive jobs, for example given a list of 10 jobs, the following will run the 1st, 3rd, 4th, 5th and 10th jobs in that list: 

`#SBATCH --array=1,3-5,10`

Similarly you can tell SLURM to schedule only a certain number at a time. This is useful if your tasks are spawning large intermediate data files and you need to manage your project space, or you want to queue jobs beyond the submission limit etc. The following will submit 200 jobs, but with a maximum of 5 running concurrently, with SLURM handling all the scheduling for you:

`#SBATCH --array=1-200%5`

## 3. Array monitoring 
Whilst an array is running, SLURM provides a "JOB-ARRAY-ID_ARRAY-TASK-ID" ID structure for the whole array. You can think of it as a "parent ID - offspring IDs". For our array with 100 jobs, an squeue might look like this:
```
JOBID
11069718_1 
11069718_2 
11069718_3 
11069718_4 
...
11069718_100 
```
 A useful tracking and tracing tip is to include these few extra bits of information in your STDOUT and STDERR filenames. The final two example #SBATCH lines above provide .OUT and .ERR filenames for your jobs with the NODE_ID (%N) the JOB_ARRAY_ID (%A) and the ARRAY_TASK_ID (%a). The %A here provides an equivalent unique job ID to "%j" in normal job submissions. Doing this means you can quickly and easily trace problems, as well as ensuring that any output or error messages are recorded uniquely for each job and not overwritten 100 times in a single file! 
 
 Should you need to stop your array once it is running, you can very easily cancel all jobs at once by simply cancelling the "parent" JOB_ARRAY_ID: 

 `scancel 11069718` 

## 4. Preparing array inputs
Next, we need to assign the specific input for each job within the array. One simple way to do this is to make a .txt list of your inputs and then use a sed command within your array script to parse this list and assign each input to a job. So for our example above, if you have a directory with 100 variant call files (.vcf) that you would like to zip and index: 

- Firstly, make a list of input files

 `ls -d -1 $PWD/*.vcf > my_vcf_filelist.txt`

 This command lists each file in the current directory that has a .vcf file extension. The -d ensure directories are listed as plain text, the -1 forces output to be one-file-per-line and the $PWD/*.vcf expands to all VCF files in the current directory with their absolute paths. This can be easily modified to suit your file structure and file types. It prevents any accidental behaviour and means your input files are specified clearly with absolute paths. We would check the length of this file (wc -l my_vcf_filelist.txt) to figure out the size of our array and adjust #SBATCH --array=1-X accordingly. 
 
- Secondly, this .txt list can then be fed into a sed command in your array submission script. Let's call it "my_vcf_filelist". We assign each line of the filelist to a SLURM_ARRAY_TASK_ID (%a) like this:

`vcffile=$(sed -n ${SLURM_ARRAY_TASK_ID}p my_vcf_filelist.txt)`

This sed line actually uses the SLURM_ARRAY_TASK_IDs as line numbers (it will have 100 since we've asked for 100 jobs as we know our fileist has 100 rows!). The "-n" stops sed printing all the lines at once, whilst the "p" instructs sed to print only the current line. The net result of these two commands is that for each iteration of the array, the SLURM_ARRAY_TASK_ID will increase by 1 and the corresponding line of the filelist will be printed to "vcffile". We then provide our dynamic variable "vcffile" to our actual job command, safe in the knowledge that it will update itself for each job in the array, ensuring all lines of our input list get run. For example: 

`bgzip -c $vcffile > "${vcffile}.gz" # compress the vcf and assign a new .gz filename`

and subsequently

`bcftools index "${vcffile}.gz" # index the compressed vcf`

## 5. A complete array example 
Putting all this together, a simple array script to zip and index 100 .vcf might look like this: 
```
#!/bin/bash
#SBATCH -p ei-medium
#SBATCH -t 0-01:00
#SBATCH --job-name=VarCall_ZIPINDEX
#SBATCH --cpus-per-task=1
#SBATCH --mem=5GB
#SBATCH --array=1-100
#SBATCH --mail-type=start,end,fail
#SBATCH --mail-user=name.surname@earlham.ac.uk
#SBATCH -o /ei/projects/my/project/directory/data/src/logs/VarCall_ZIPINDEX_%N_%A.%a.OUT
#SBATCH -e /ei/projects/my/project/directory/data/src/logs/VarCall_ZIPINDEX_%N_%A.%a.ERR

# load packages
source package c92263ec-95e5-43eb-a527-8f1496d56f1a # samtools-1.18 includes bcftools-1.18

# inputs
filelist=$1 # text list of 100 vcf files 

# assign each line to an array job
vcffile=$(sed -n ${SLURM_ARRAY_TASK_ID}p ${filelist})
echo "vcffile is $vcffile"           # optional sanity check - write filename to std.out each time 

# Job commands 
bgzip -c $vcffile > "${vcffile}.gz"  # compress the vcf and assign a new .gz filename
bcftools index "${vcffile}.gz"       # index the zipped file    
```
## 6. Submitting an array 
Saved as "run_VCF_ZipIndex_array.sh", your array can be run simply: 

`sbatch run_VCF_ZipIndex_array.sh /path/to/my_vcf_filelist.txt`