[elastiq](https://github.com/dberzano/elastiq) is a daemon responsible for creating and destroying the slave nodes in the network. Its status can be managed with root privileges and tools such `systemctl`. 

Configs for elastiq are stored in the `/etc/elastiq.conf` file:
* `idle_for_time_s`: inactivity time after which a slave node is killed
* `n_jobs_per_vm` : number of jobs on each slave node. Please send only one job per VCPU
* `flavour` : flavour of the slave vms, see [here](http://www.pd.infn.it/cloud/Users_Guide/html-desktop/#Flavors)
* `user_data_b64` : post-creation script for the slave vms encoded in a Base64 formatted string. It essentially installs and configures HTCondor and Docker. If you want to edit these informations decode and re-encode the string [here](https://www.base64decode.org).
* `image-id` : the ID of the image that will be used to spawn the slave nodes. To obtain such ID you need to [access the Cloud through the euca2ools EC2 command line tools](http://www.pd.infn.it/cloud/Users_Guide/html-desktop/#AccessingtheCloudthroughEC2) (for Mac users: use [Homebrew](https://brew.sh/index_it.html) to install the `euca2ools` formula) and then look for the desired ID (`ami-<...>`) with the command
    ```shell
    $ euca-describe-images -I ${EC2_ACCESS_KEY} -S ${EC2_SECRET_KEY} -U ${EC2_URL} --debug 2>&1 | grep 'imageId\|name' | sed 'N;s/\n/ /'
    ```
Currently the `gerda-base` image, based on CENTOS7, is used to spawn the slave nodes. 
* in the `[quota]` section you can set the minimum and maximum number of slave nodes for the cluster

**Remember to apply your changes with `sudo systemctl restart elastiq`.** (N.B. maybe also a `sudo systemctl restart condor`...)

### Notes
**Important: don't poweroff or delete the slave nodes manually** otherwise HTCondor will get really angry! To safely delete the unwanted slave nodes just wait the idle time (if you want to recreate the slave nodes that are always active by default change the `min_vms` line in `/etc/elastiq.conf`, restart the daemon and wait the idle time (maybe change it to a smaller value); then modify again the elastiq config file upon your actual needs).