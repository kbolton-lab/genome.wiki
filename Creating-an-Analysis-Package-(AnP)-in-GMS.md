**We will walk through the 5 major steps for creating and releasing an Analysis Project (AnP) through the GMS pipeline.**
<br>

![](https://github.com/bolton-lab/genome/blob/master/wiki_images/AnP.png)

## Five Parts
1. Create and view AnP in GMS
2.
3.
4.
5.

### Setup
First you need to `gsub` into a GMS shell for access to `genome queries`.  In order to do on compute1 you first need update your `.bashrc` as described [here](https://github.com/genome/genome/wiki/Docker):
```bash
export PATH=$PATH:/storage1/fs1/bga/Active/gmsroot/gc2560/core/env/v2/bin
if [[ -f /gscmnt/gc2560/core/env/v2/bashrc ]]; then
  source /gscmnt/gc2560/core/env/v2/bashrc
fi
```
You may also want to update your `LSF_DOCKER_VOLUMES` if you have not done so already.
```bash
export GROUP=bolton
export LSF_DOCKER_VOLUMES="$HOME:$HOME $LSF_DOCKER_VOLUMES /scratch1/fs1/$GROUP:/scratch1/fs1/$GROUP /storage1/fs1/$GROUP/Active:/storage1/fs1/$GROUP/Active /storage1/fs1/bga/Active:/storage1/fs1/bga/Active"
export LSF_COMPUTE_GROUP=compute-$GROUP
```
Now you are able to `gsub` into a shell by simply typing `gusb` or `gsub  -G compute-bolton`

### Create and view AnP in GMS

To create a new AnP you will use the genome subcommand for Analysis project `
```bash
MY_AnP="HIV_WES"
genome analysis-project create --environment prod-builder $MY_AnP
```
And you can view your project with command
```
genome analysis-project view $MY_AnP
```


For more background you can view both the archived [gms](https://github.com/genome/gms/wiki) wiki for compute0 or the new [genome](https://github.com/genome/genome/wiki) wiki for updated compute1 documentation.

#### Helpful links
- test
- test3
