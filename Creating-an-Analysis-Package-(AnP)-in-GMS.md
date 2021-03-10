**We will walk through the 5 major steps for creating and releasing an Analysis Project (AnP) through the GMS pipeline.**
<br>

![](https://github.com/bolton-lab/genome/blob/master/wiki_images/AnP.png)

## Five Parts
1. Create and view AnP in GMS
2. Pull instrument data from LIMS to GMS and add to AnP
3. Update project config items
4. Create an environment config item
5. Release the AnP for auto model creation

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

### 1. Create and view AnP in GMS
![](https://github.com/bolton-lab/genome/blob/master/wiki_images/AnP_1.png)

To create a new AnP you will use the genome subcommand for Analysis project `
```bash
MY_AnP="HIV_WES"
genome analysis-project create --environment prod-builder $MY_AnP
```
There are default "config" files to choose.  You can add your own config files but (see step [3](#3-update-project-config-items)):
![](https://github.com/bolton-lab/genome/blob/master/wiki_images/config_select.png)
More about config files and 

And you can view your project with command with:
```
genome analysis-project view $MY_AnP
```

### 2. Pull instrument data from LIMS to GMS and add to AnP
First we need to pull the data in from LIMS if not already in GMS.  We can check first to see if the instrument data performed by MGI is in GMS by searching for it.  If it in GMS this will return information and not if only in LIMS:
```bash
instrument_id=2903796704
genome instrument-data list solexa id=$instrument_id
```
If the data has not been pulled in to GMS we can pull it in if we know the "work order id":
```bash
work_order=2862316
/gsc/scripts/opt/genome/bin/genome-site-tgi import-data-for-work-order --work-order-id=$work_order
```
If the data is already in GMS there should be a message telling you this if you run the above command.  Sometimes you may not know the work order id and if you do not have LIMS access you may be able to the work order id with the command below and the work order is in parentheses.
```bash
genome project-part list -f entity_id=$instrument_id --show project
```
![](https://github.com/bolton-lab/genome/blob/master/wiki_images/work_order.png)
<br>
<br>
You are now ready to add your instrument data to your AnP.  This can be done in multiple ways but I find if you have a CSV of the instrument data you can read into R and collapse to a comma separated list and then copy and paste such as:
```R
HIV <- read.csv("~/Bolton/HIV/id.csv", header=T)
paste0(HIV$instrument_data_id, collapse=",")
```
```bash
genome analysis-project add-instrument-data $MY_AnP 2903796704,2903796693,2903796626,2903796919,...
```
Now you will see your data in your AnP.
<br>  
![](https://github.com/bolton-lab/genome/blob/master/wiki_images/AnP_1_2.png)

### 3. Update project config items 
For more background you can view both the archived [gms](https://github.com/genome/gms/wiki) wiki for compute0 or the new [genome](https://github.com/genome/genome/wiki) wiki for updated compute1 documentation.

#### Helpful links
- test
- test3
