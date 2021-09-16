# Introduction:
### What is DRBD :
Distributed Replicated Block Device (DRBD) mirrors block devices among multiple hosts. Block devices such as hard disks, partitions, logical volumes, etc, can be mirrored to form high availability (HA) clusters. DRBD component manages replication of your data at the block device level.

### Terminology :
**Resource:** 
A resource is a set of things that form a replicated data set. It consists of a resource name, volumes, DRBD devices and a connection.

**Resource name:** 
Any arbitrary ASCII string excluding white space.

**Volumes:** 
Every resource consists of a set of volumes that share a single replication stream. Volumes contain the data set and some meta-data used by DRBD itself.

**DRBD device:** 
A virtual block device /dev/drbdX, corresponds to each volume in the resource, where X is the device's minor number.

**Connection:** 
A communication link between two nodes. Each resource will have exactly one connection.

### Components :

DRBD functionalities are implemented in the following components:

**drbd:** This is a kernel module the core which actually does the work for us.

**drbdadm:** This is a userland administrative tool. It reads the configuration file and invokes the following tools with the required parameters, to get the job done.

**drbdsetup:** This is a userland administrative tool. It configures the drbd kernel module. Usually, direct invocation by the user is not required. drbdadmin invokes whenever required.

**drbdmeta:** This userland administrative tool manipulates the meta data structure. Usually, direct invocation is not required.

### Redundancy modes :
**Single primary mode:** In this mode, a DRBD resource takes the primary role on only one cluster member at a time. Since only the primary manipulates data, non-sharing file systems like ext3 and ext4 can be used in this configuration. This approach is used to set up a fail-over (HA) capable cluster.

**Dual primary mode:** In this mode, a DRBD resource takes the primary role on both the cluster members at a time. Since both nodes manipulate data, a sharing file system with distributed locking mechanisms like OCFS2 and GFS is required. This approach is used for load-balancing a cluster.


### Replication modes :

**Asynchronous (Protocol A):** 
In this mode, a write operation on the primary is considered complete as soon as it is written on the local disk and is put in the TCP send buffer for replicating in peers. Data loss in the secondary may occur if the secondary fails before this write actually gets a chance to reach the secondary node disk.

**Semi-synchronous (Protocol B):** 
In this mode, a write operation on the primary is considered complete as soon as it is written on the local disk and the former has reached the peer node (not written to peer disk yet). Forced failure may not cause data loss, because the primary can detect that data has not reached a peer, so marks it as a failure and takes necessary action. But if the secondary fails after the data has reached it and before it is written to its local disk, data loss will occur.

**Synchronous (Protocol C):** 
A write operation on the primary is considered complete only after both primary and secondary disks confirm the write. So, data protection is ensured in case of the previous two failure scenarios. This is the most common replication mode.

# Environment:

3 Servers and one Floating IP required. 

Here I am using below servers and Floating IP : 10.0.0.200

`10.0.0.62       uma-1`

`10.0.0.63       uma-2`

`10.0.0.15       uma-3`

We need oci setup, IAM permission, vnic-id (for both nodes) for switch IP address on OCI instance. 

**`~/.oci $ cat config`**

`[DEFAULT]`

`user=XXXXXXX`

`fingerprint=XXXXXXX`

`key_file=/root/.oci/oci_api_key.pem`

`tenancy=XXXXXXX`

`region=XXXXXXX`


`IAM Private key in /root/.oci/oci_api_key.pem`

**Final Setup looks like below**

uma-1 : Mailbox, Mariadb Master, DRDB

uma-2 : Mailbox, Mariadb Master, DRDB

uma-3 : LDAP, MTA, Proxy

# Setup DRBD on Two Nodes (uma-1 & uma-2)

The ntp package and drbd8-utils should be installed on both nodes to ensure we can proceed with the DRBD Pacemaker HA Cluster.
We should also make sure that NTP, Network Time Protocol is installed for accurate time:

`$ sudo apt-get update`

`$ sudo apt-get install -y drbd8-utils ntp`

With this installed you want to make sure that you can resolve you hostname to the IP Address you want you use in the cluster. 
In the example we use two hosts `uma-1` and `uma-2` and in each `/etc/hosts` file we have the same entries:

`127.0.0.1	localhost`

`10.0.0.62       uma-1`

`10.0.0.63       uma-2`

`10.0.0.15       uma-3`

Additionally on both nodes we should have and additional unused disk, same size on each host so that we can replicate data. 50 GB is the size of the disk I am using. We do  not format the disk but ensure that it is clean with the command `dd`:

`$ sudo dd if=/dev/zero of=/dev/sdb status=progress`

On both nodes, load the DRBD module.

`$ modprobe drbd`

On both nodes, verify the module loaded or not.

`$ lsmod | grep drbd`

`drbd                  405309  0`

`libcrc32c              12644  2 xfs,drbd`


## Configure DRBD:
Create a DRBD resource file `zimbra.res`, it should be end with `.res` file extension.
Create the following `/etc/drbd.d/zimbra.res` file on both nodes.

```bash

resource zimbra {
protocol C;
on uma-1 {
                device /dev/drbd0;
                disk /dev/sdb;
                address 10.0.0.62:7788;
                meta-disk internal;
        }
        on uma-2 {
                device /dev/drbd0;
                disk /dev/sdb;
                address 10.0.0.63:7788;
                meta-disk internal;
        }
}
```

**Resource zimbra** - The resource name zimbra.

**Protocol C** - Resources are configured to use fully synchronous replication (Protocol C).

**device /dev/drbd0** - logical device name used for the block device. (Should be common on both nodes)

**disk /dev/sdb** - Dedicated local disk used for replication.

**address 10.0.0.62:7788** - To define the dedicated network to be used for the replication and resource uses TCP port 7788

**meta-disk internal** - To use internal Meta data.



**Copy the DRBD resource file to second node:**

`/etc/drbd.d/zimbra.res` file should same on both nodes. 


**Starting and Enabling the DRBD Daemon (simultaneously on both nodes):**

```bash
$ systemctl start drbd
$ systemctl enable drbd
```

**Initialize the DRBD meta data storage:**

On both nodes, use below commands to initialize the meta data storage.

```bash
$ drbdadm create-md zimbra
$ drbdadm up zimbra
```

**Define the DRBD Primary node as first node (run on first node):**

`$ drbdadm -- --overwrite-data-of-peer primary zimbra`

This step will do the first DRBD synchronization. Here, you'll need to wait until the DRBD volume is fully in sync. You can monitor the proccess by issuing the following command in any of the servers:

`$ while true; do clear; cat /proc/drbd; sleep 10;done`


This command will put a "loop" showing the status of the DRBD. It will be fully sinchronized when it reaches 100% percent. Once this happens, you can continue to next steps.


**Checking the DRBD Status:**

``` bash
$ cat /proc/drbd
version: 8.4.7-1 (api:1/proto:86-101)
GIT-hash: 3a6a769340ef93b1ba2792c6461250790795db49 build by phil@Build64R7, 2016-01-12 14:29:40
 0: cs:Connected ro:Primary/Secondary ds:UpToDate/UpToDate C r-----
    ns:1048508 nr:0 dw:0 dr:1049236 al:8 bm:0 lo:0 pe:0 ua:0 ap:0 ep:1 wo:f oos:0

```

**Create and mount the Filesystem of DRBD device on first node:**

``` bash
$ mkfs.ext3 /dev/drbd0
$ mkdir -p /mnt/zimbra
$ mount /dev/drbd0 /mnt/zimbra
```

Now while this is very good, nothing has been automated. To have the other node service this we must first un-mount the device, change primary to secondary, change secondary to primary and mount the device. Hardly highly available. This is where the Cluster Resource Manager comes into play to manage this for us.


# Setup Corosync & Corosync

**Pacemaker:**

Pacemaker is a cluster resource manager (CRM) that manages the resources that make up the cluster, such as IP addresses, mount points, file systems, DRBD devices, services such as MySQL or Apache and so on. Basically everything that can be monitored, stopped, started and moved around between nodes.

**Corosync**

Corosync provides cluster infrastructure functionality. Corosync provides messaging and membership functionality. Corosync maintains the quorum information. This feature has been utilized by pacemaker to provide high availability solution.

We will use Pacemaker as our Cluster Resource Manager and support can be gained for this from Linbit as with DRBD. When installing Pacemaker we will also install Corosync that is used to sync the Pacemaker cluster details.

On both nodes we must first ensure that the DRBD service is not enabled on either node.

`$ sudo systemctl disable drbd`

We should also ensure that the directory is not mounted and the drbd device is not in use on either node:

``` bash
$ sudo umount /mnt/zimbra
$ sudo drbdadm down zimbra
```

**Install Pacemaker on both nodes:**

`$ apt-get install -y pacemaker pcs`


Create the following `/etc/corosync/corosync.conf` file on both nodes.

``` bash
totem {
  version: 2
  cluster_name: zimbra
  secauth: off
  transport:udpu
  interface {
    ringnumber: 0
    bindnetaddr: 10.0.0.0
    broadcast: yes
    mcastport: 5405
  }
}

nodelist {
  node {
    ring0_addr: 10.0.0.62
    name: 10.0.0.62
    nodeid: 1
  }
  node {
    ring0_addr: 10.0.0.63
    name: 10.0.0.63
    nodeid: 2
  }
}

logging {
    to_logfile: yes
    logfile: /var/log/corosync/corosync.log
    to_syslog: yes
}

quorum {
  provider: corosync_votequorum
  two_node: 1
  wait_for_all: 1
  last_man_standing: 1
  auto_tie_breaker: 0
}
```


**In both servers, authorize both nodes:**

`$ pcs cluster auth 10.0.0.62 10.0.0.63 -u hacluster -p hacluster --debug`


**Restart corosync and start pacemaker on both nodes:**

``` bash
$ systemctl restart corosync
$ systemctl start pacemaker
```

**Start and enable pcsd daemon on both nodes**

``` bash
$ systemctl start pcsd
$ systemctl enable pcsd
```

**Set below properties for the cluster:**

``` bash
$ pcs property set stonith-enabled=false
$ pcs property set start-failure-is-fatal=false
$ pcs property set no-quorum-policy=ignore
```


**Integrate DRBD resource to the cluster:**

`pcs` is utility to queue up several changes into a file and commit those changes automatically.

`CIB`: Cluster Information Base 

We should not edit the `cib.xml` configuration file directly

`Location : /var/lib/pacemaker/cib/cib.xml`

You can save the raw cluster configuration to a specified file with the pcs cluster cib filename command

`$ pcs cluster cib drbd_cfg`


**Create DRBD data device resource**

`$ pcs -f drbd_cfg resource create DrbdData ocf:linbit:drbd drbd_resource=zimbra op monitor interval=60s`


**Create a clone resource to allow the resource to run on both nodes at the same time**

`$ pcs -f drbd_cfg resource master DrbdDataClone DrbdData master-max=1 master-node-max=1 clone-max=2 clone-node-max=1 notify=true`


After we are done with all the changes, you can commit them all at once by pushing the `drbd_cfg` file into the live CIB.


`$ pcs cluster cib-push drbd_cfg`

CIB updated

**Create DRBD filesystem resource**

`$ pcs cluster cib fs_cfg`


**Create a filesystem resource to mount the DRBD device on the mountpoint**

`$ pcs -f fs_cfg resource create DrbdFS Filesystem device="/dev/drbd0" directory="/mnt/zimbra" fstype="ext3"`


**Set Constraint priority and resource order to start and stop for the resources**

`$ pcs  -f fs_cfg constraint colocation add DrbdFS with DrbdDataClone INFINITY with-rsc-role=Master`

`$ pcs  -f fs_cfg constraint order promote DrbdDataClone then start DrbdFS`


**Update the changes**

`$ pcs cluster cib-push fs_cfg`


**Check cluster status**

`$ pcs status`

``` bash
Cluster name: zimbra
Stack: corosync
Current DC: 10.0.0.63 (version 1.1.14-70404b0) - partition with quorum
2 nodes and 6 resources configured

Online: [ 10.0.0.62 10.0.0.63 ]

Full list of resources:

 Master/Slave Set: DrbdDataClone [DrbdData]
     Masters: [ 10.0.0.62 ]
     Slaves: [ 10.0.0.63 ]
 DrbdFS	(ocf::heartbeat:Filesystem):	Started 10.0.0.62
 Cluster_VIP	(ocf::heartbeat:IPaddr2):	Started 10.0.0.62
 
PCSD Status:
  10.0.0.62: Online
  10.0.0.63: Online

Daemon Status:
  corosync: active/enabled
  pacemaker: active/enabled
  pcsd: active/enabled
  
```

**we need to enable all our cluster related services in both nodes:**
  
``` bash
$ systemctl enable corosync
$ systemctl enable pacemaker
$ systemctl enable pcsd
$ systemctl enable drbd
```

**Add Startup Script for DRBD:**

Whenever you failover, be sure to check the status of both DRBD (`cat /proc/drbd`) and PCS (`pcs status`).  Due to the slow startup of DRBD, I added the following script to run after bootup to make sure DRBD was up and running:

Create `/root/startup/postboot.sh` file in both nodes with below script.

``` bash
#!/bin/bash
PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/root/bin:/bin:/sbin/
export PATH
Check_Device(){
	device=$1
	until [ -b "$device" ]
	do
	     sleep 5
	done
	echo "`date +%Y-%m-%d:%H:%M:%S` :: $device exist." > /tmp/drbd.out

}
Check_Device /dev/sdb
echo "`date +%Y-%m-%d:%H:%M:%S` :: DRBD Status" >> /tmp/drbd.out
/bin/cat /proc/drbd >> /tmp/drbd.out
echo "`date +%Y-%m-%d:%H:%M:%S` :: attaching drbd resource" >> /tmp/drbd.out
/sbin/drbdadm attach zimbra >> /tmp/drbd.out
echo "`date +%Y-%m-%d:%H:%M:%S` :: DRBD Status" >> /tmp/drbd.out
/bin/cat /proc/drbd >> /tmp/drbd.out

```

`$ chmod 755 /root/startup/postboot.sh`

To create the script above, and ensure that it runs each time the system starts, I created it as a service on both nodes.  To do this, I created a file called `postboot.service` in `/etc/systemd/system/` ,the file has the following contents:

`$ cat postboot.service`

``` bash
[Unit]
Description=Script to run things after everything else starts
After=network.target

[Service]
Type=simple
ExecStart=/root/startup/postboot.sh
TimeoutStartSec=0

[Install]
WantedBy=default.target
```

To enable this, run this command on both nodes:

``` bash
$ systemctl enable postboot.service
$ systemctl start postboot.service
```

**Installing the OCI CLI**

We need OCI CLI and below details to switch floating IP between both nodes.

Please follow https://docs.oracle.com/en-us/iaas/Content/Network/Tasks/managingVNICs.htm

Once you done with OCI CLI setup, config file looks like below.

``` bash
$ cat /root/.oci/config 
[DEFAULT]
key_file=/root/.oci/oci_api_key.pem
user=XXXX
fingerprint=XXXX
tenancy=XXXX
region=XXXX
```

IAM Private key in /root/.oci/oci_api_key.pem


To switch floating IP between both nodes we need vnic-id's of both nodes.
To create and get vnic-id please follow https://docs.oracle.com/en-us/iaas/Content/Network/Tasks/managingVNICs.htm

**Integrating Linux Corosync/Pacemaker with OCI CLI**

Take backup of `/usr/lib/ocf/resource.d/heartbeat/IPaddr2`

Add below script in `/usr/lib/ocf/resource.d/heartbeat/IPaddr2` after 63rd line (Between # OCF_RESKEY_CRM_meta_clone_max and # Initialization: )

``` bash
#### OCI vNIC variables
server="`hostname -s`"
node1vnic="ocid1.vnic.oc1.iad.abuwcljsxqlal7dtdw7fpg4phkbfypdjax344ful26hjbjbeaswvzvn6tkua"
node2vnic="ocid1.vnic.oc1.iad.abuwcljs6ujaeozcwhs5o6runb65m52astreb2tlzukv2m7pq7rxmwhg2xda"
vnicip="10.0.0.200"
touch /tmp/error.log

#### OCI/IPaddr Integration
if [ $server = "uma-1" ]; then
        /usr/local/bin/oci network vnic assign-private-ip --unassign-if-already-assigned --vnic-id $node1vnic --ip-address $vnicip >/tmp/error.log 2>&1

else
        /usr/local/bin/oci network vnic assign-private-ip --unassign-if-already-assigned --vnic-id $node2vnic --ip-address $vnicip >/tmp/error.log 2>&1
fi
```

Replace `node1vnic` and `node2vnic` by your own `OCI vNICs OCIDs`.

Replace `/usr/local/bin/oci` path in case you have installed OCI CLI in a different location.

Replace `uma-1 hostname` entry by your own Cluster nodes hostname ones.

**Create VIP resource (IP: 10.0.0.200):**

``` bash
$ pcs resource create Cluster_VIP ocf:heartbeat:IPaddr2 ip=10.0.0.200 cidr_netmask=24 op monitor interval=20s
$ pcs constraint colocation add DrbdFS Cluster_VIP INFINITY
$ pcs constraint order DrbdFS then Cluster_VIP
```


# Zimbra setup on third node (LDAP + MTA + Proxy):

Node : uma-3 (10.0.0.15)

`/etc/hosts` must contain below entries

``` bash
10.0.0.200      uma.synacor.tk         uma
10.0.0.15       uma-3.synacor.tk       uma-3

```

Select the below packages to install

``` bash
zimbra-ldap
zimbra-logger
zimbra-mta
zimbra-dnscache
zimbra-snmp
zimbra-memcached
zimbra-proxy
```

# Zimbra setup on First node (LDAP + MTA + Proxy):

**Install Mailbox on uma-1**

Change hostname of `uma-1` to `uma`

`$ hostnamectl set-hostname uma`

`/etc/hosts must` contain below entries

``` bash
10.0.0.200      uma.synacor.tk         uma
10.0.0.15       uma-3.synacor.tk       uma-3
```

Select the below packages to install

``` bash
zimbra-apache
zimbra-convertd
zimbra-core
zimbra-logger
zimbra-spell
zimbra-store
```

After Installation change `hostname` to `uma-1`

`$ hostnamectl set-hostname uma-1`

Remove below entry from `/etc/hosts`

`10.0.0.200      uma.synacor.tk         uma`


`/etc/hosts` must contain below entries

``` bash
10.0.0.62       uma-1.synacor.tk       uma-1
10.0.0.63       uma-2.synacor.tk       uma-2
10.0.0.15       uma-3.synacor.tk       uma-3
```

# Zimbra setup on Second node (LDAP + MTA + Proxy):

**Install Mailbox on uma-2 **

Change `hostname` of `uma-2` to `uma`

`$ hostnamectl set-hostname uma`


`/etc/hosts` must contain below entries

``` bash
10.0.0.200      uma.synacor.tk         uma
10.0.0.15       uma-3.synacor.tk       uma-3
```

Select the below packages to install

``` bash
zimbra-apache
zimbra-convertd
zimbra-core
zimbra-logger
zimbra-spell
zimbra-store
```

After Installation change `hostname` to `uma-2`

`$ hostnamectl set-hostname uma-2`

Remove below entry from `/etc/hosts`

`10.0.0.200      uma.synacor.tk         uma`


`/etc/hosts` must contain below entries

``` bash
10.0.0.62       uma-1.synacor.tk       uma-1
10.0.0.63       uma-2.synacor.tk       uma-2
10.0.0.15       uma-3.synacor.tk       uma-3
```

**Run below commands on both nodes (uma-1 & uma-2)**

``` bash
cd /opt/zimbra/
ln -sf /mnt/zimbra/index .
ln -sf /mnt/zimbra/store .
```

**Add below script in both nodes (uma-1 & uma-2):**


`vi /usr/lib/ocf/resource.d/heartbeat/zimbractl`

``` bash
#!/bin/sh
#
# Resource script for Zimbra
#
# Description:  Manages Zimbra as an OCF resource in
#               an high-availability setup.
#
# Author:       Adrian Gibanel 
# <adrian.gibanel@btactic.com> : Original Author
# License:      GNU General Public License (GPL)
# Note:  Aimed at an active/passive cluster originally
#               Inspired from postfix OCF script
#  Inspired from Ubuntu LSB script.
#  Not sure it will work
#  for other distros without modifying
#
#
#   usage: $0 {start|stop|reload|status
#              |monitor|validate-all|meta-data}
#
#       The "start" arg starts Zimbra
#
#       The "stop" arg stops it.
#
# OCF parameters:
#  OCF_RESKEY_binary
#  OCF_RESKEY_config_dir
#  OCF_RESKEY_parameters
#
######################

# Initialization:

: ${OCF_FUNCTIONS_DIR=${OCF_ROOT}/lib/heartbeat}
. ${OCF_FUNCTIONS_DIR}/ocf-shellfuncs

: ${OCF_RESKEY_binary="zmcontrol"}
: ${OCF_RESKEY_zimbra_dir="/opt/zimbra"}
: ${OCF_RESKEY_zimbra_user="zimbra"}
: ${OCF_RESKEY_zimbra_group="zimbra"}
USAGE="Usage: $0 {start|stop|reload\
|status|monitor|validate-all|meta-data}";

###############################

usage() {
    echo $USAGE >&2
}

meta_data() {
        cat <<END
<?xml version="1.0"?>
<!DOCTYPE resource-agent SYSTEM "ra-api-1.dtd">
<resource-agent name="zimbra">
<version>0.1</version>
<longdesc lang="en">
This script manages Zimbra as an
OCF resource in a high-availability setup.
</longdesc>
<shortdesc lang="en">
Manages a highly available Zimbra mail server instance
</shortdesc>

<parameters>

<parameter name="binary" unique="0" required="0">
<longdesc lang="en">
Short name to the Zimbra control script.
For example, "zmcontrol".
</longdesc>
<shortdesc lang="en">
Short name to the Zimbra control script</shortdesc>
<content type="string" default="zmcontrol" />
</parameter>

<parameter name="zimbra_dir" unique="1" required="0">
<longdesc lang="en">
Full path to Zimbra directory.
For example, "/opt/zimbra".
</longdesc>
<shortdesc lang="en">
Full path to Zimbra directory</shortdesc>
<content type="string" default="/opt/zimbra" />
</parameter>

<parameter name="zimbra_user" unique="1" required="0">
<longdesc lang="en">
Zimbra username.
For example, "zimbra".
</longdesc>
<shortdesc lang="en">Zimbra username</shortdesc>
<content type="string" default="zimbra" />
</parameter>

<parameter name="zimbra_group"
 unique="1" required="0">
<longdesc lang="en">
Zimbra group.
For example, "zimbra".
</longdesc>
<shortdesc lang="en">Zimbra group</shortdesc>
<content type="string" default="zimbra" />
</parameter>

</parameters>

<actions>
<action name="start"   timeout="360s" />
<action name="stop"    timeout="360s" />
<action name="reload"  timeout="360s" />
<action name="monitor" depth="0"  timeout="40s"
 interval="60s" />
<action name="validate-all"  timeout="360s" />
<action name="meta-data"  timeout="5s" />
</actions>
</resource-agent>
END
}

command()
{
  if [ -f ${zimbra_dir}/redolog/redo.log ]; then
    chown -f ${zimbra_user}:${zimbra_group} \
      ${zimbra_dir}/redolog/redo.log
  fi

  su - ${zimbra_user} -c "${binary} $1 </dev/null"
}

running() {
    # run Zimbra status
    command status
}


zimbra_status()
{
    running
}

zimbra_start()
{
    # if Zimbra is running return success
    if zimbra_status; then
        ocf_log info "Zimbra already running."
        return $OCF_SUCCESS
    fi

    # start Zimbra
    command startup
    ret=$?
    if [ -d /var/lock/subsys -a $ret -eq 0 ]; then
      touch /var/lock/subsys/zimbra
    fi

    if [ $ret -ne 0 ]; then
        ocf_log err "Zimbra returned error." $ret
        return $OCF_ERR_GENERIC
    fi

    # grant some time for
    # startup/forking the sub processes
    sleep 2

    # initial monitoring action
    running
    ret=$?
    if [ $ret -ne $OCF_SUCCESS ]; then
     ocf_log err "Zimbra failed \
 initial monitor action." $ret
     return $OCF_ERR_GENERIC
    fi

    ocf_log info "Zimbra started."
    return $OCF_SUCCESS
}


zimbra_stop()
{
    # if Zimbra is not running return success
    if ! zimbra_status; then
        ocf_log info "Zimbra already stopped."
        return $OCF_SUCCESS
    fi

    # stop Zimbra
    command shutdown
    ret=$?

    if [ -d /var/lock/subsys -a $ret -eq 0 ]; then
      rm -f /var/lock/subsys/zimbra
    fi

    if [ $ret -ne 0 ]; then
        ocf_log err "Zimbra returned \
an error while stopping." $ret
        return $OCF_ERR_GENERIC
    fi

    # grant some time for shutdown and recheck 5 times
    for i in 1 2 3 4 5; do
        if zimbra_status; then
            sleep 1
        fi
    done

    # escalate to abort if we did not stop by now
    # @TODO shall we loop here too?
    if zimbra_status; then
        ocf_log err "Zimbra failed to stop. \
Escalating to 'abort'."

	ORPHANED=`ps -u ${zimbra_user} -o \
"pid="` && kill -9 $ORPHANED 2>&1
        ret=$?
        sleep 10

        # zimbra abort did not succeed
        if zimbra_status; then
            ocf_log err "Zimbra failed to abort."
            return $OCF_ERR_GENERIC
        fi
    fi

    ocf_log info "Zimbra stopped."
    return $OCF_SUCCESS
}

zimbra_reload()
{
    if zimbra_status; then
        ocf_log info "Reloading Zimbra."
        command reload
    fi
}

zimbra_monitor()
{
    if zimbra_status; then
        return $OCF_SUCCESS
    fi

    return $OCF_NOT_RUNNING
}

zimbra_validate_all()
{
    # check zimbra_dir parameter
    if [ ! -d "$zimbra_dir" ]; then
      ocf_log err "Zimbra directory \
'$config_dir' does not exist." $ret
      return $OCF_ERR_INSTALLED
    fi
    # check that the Zimbra binaries 
    # exist and can be executed
    if ! have_binary \
"${zimbra_dir}/bin/${binary}" ; then
      return $OCF_ERR_INSTALLED
    fi

    # check permissions
    user=${zimbra_user}
    zimbra_writable_dirs="${zimbra_dir}/conf"
    for dir in "$zimbra_writable_dirs"; do
        if ! su -s /bin/sh - \
$user -c "test -w $dir"; then
            ocf_log err "Directory \
'$dir' is not writable by user '$user'."
            exit $OCF_ERR_PERM;
        fi
    done

    return $OCF_SUCCESS
}

#
# Main
#

if [ $# -ne 1 ]; then
    usage
    exit $OCF_ERR_ARGS
fi

binary=$OCF_RESKEY_binary
zimbra_dir=$OCF_RESKEY_zimbra_dir
zimbra_user=$OCF_RESKEY_zimbra_user
zimbra_group=$OCF_RESKEY_zimbra_group
parameters=$OCF_RESKEY_parameters

# debugging stuff
#echo OCF_RESKEY_binary=$OCF_RESKEY_binary \
# >> /tmp/prox_conf_$OCF_RESOURCE_INSTANCE
#echo OCF_RESKEY_binary=$OCF_RESKEY_zimbra_dir \
#>> /tmp/prox_conf_$OCF_RESKEY_zimbra_dir
#echo OCF_RESKEY_binary=$OCF_RESKEY_zimbra_user \
#>> /tmp/prox_conf_$OCF_RESKEY_zimbra_user
#echo OCF_RESKEY_binary=$OCF_RESKEY_zimbra_group \
#>> /tmp/prox_conf_$OCF_RESKEY_zimbra_group
#echo OCF_RESKEY_binary=$OCF_RESKEY_parameters \
#>> /tmp/prox_conf_$OCF_RESKEY_parameters


# build Zimbra options string 
# *outside* to access from each method
OPTIONS=''
OPTION_CONFIG_DIR=''

# check if the Zimbra config_dir exist
if [ "x$config_dir" != "x" ]; then
    # check for postconf binary
    #check_binary "${zimbra_dir}/bin/${binary}"

    # remove all trailing slashes
    zimbra_dir=`echo $zimbra_dir | sed 's/\/*$//'`

fi

case $1 in
    meta-data)  meta_data
                exit $OCF_SUCCESS
                ;;

    usage|help) usage
                exit $OCF_SUCCESS
                ;;
esac

zimbra_validate_all
ret=$?

#echo "debug[$1:$ret]"
LSB_STATUS_STOPPED=3
if [ $ret -ne $OCF_SUCCESS ]; then
    case $1 in
    stop)       exit $OCF_SUCCESS ;;
    monitor)    exit $OCF_NOT_RUNNING;;
    status)     exit $LSB_STATUS_STOPPED;;
    *)          exit $ret;;
    esac
fi

case $1 in
    monitor)    zimbra_monitor
                exit $?
                ;;
    start)      zimbra_start
                exit $?
                ;;

    stop)       zimbra_stop
                exit $?
                ;;

    reload)     zimbra_reload
                exit $?
                ;;

    status)     if zimbra_status; then
                    ocf_log info "Zimbra is running."
                    exit $OCF_SUCCESS
                else
                    ocf_log info "Zimbra is stopped."
                    exit $OCF_NOT_RUNNING
                fi
                ;;

    validate-all)   exit $OCF_SUCCESS
                    ;;

    *)          usage
                exit $OCF_ERR_UNIMPLEMENTED
                ;;
esac

```

`$ chmod 755 /usr/lib/ocf/resource.d/heartbeat/zimbractl`


**In the first node (uma-1) proceed to create the service in the cluster:**

`$ pcs resource create svczimbra ocf:heartbeat:zimbractl op monitor interval=30s`


**Clone the resource to run on both nodes:**

`$ pcs resource clone svczimbra clone-max=2 clone-node-max=1`

**Add proper constraint in order to link the VIP with the resource**

`$ pcs constraint order Cluster_VIP then svczimbra-clone`


# Setup Mariadb Master-Master on both nodes (uma-1 & uma-2)

**Master Server 1 (uma-1 10.0.0.62)**

Edit `/opt/zimbra/conf/my.cnf` and add following:

``` bash
server-id = 1	
log_bin = /opt/zimbra/log/mysql-bin.log
binlog_do_db = backup
binlog_do_db = chat
binlog_do_db = information_schema
binlog_do_db = mysql
binlog_do_db = performance_schema
binlog_do_db = test
binlog_do_db = zimbra
binlog_do_db = mboxgroup1
binlog_do_db = mboxgroup2
binlog_do_db = mboxgroup3
binlog_do_db = mboxgroup4
binlog_do_db = mboxgroup5
binlog_do_db = mboxgroup6
binlog_do_db = mboxgroup7
binlog_do_db = mboxgroup8
binlog_do_db = mboxgroup9
binlog_do_db = mboxgroup10
binlog_do_db = mboxgroup11
binlog_do_db = mboxgroup12
binlog_do_db = mboxgroup13
binlog_do_db = mboxgroup14
binlog_do_db = mboxgroup15
binlog_do_db = mboxgroup16
binlog_do_db = mboxgroup17
binlog_do_db = mboxgroup18
binlog_do_db = mboxgroup19
binlog_do_db = mboxgroup20
binlog_do_db = mboxgroup21
binlog_do_db = mboxgroup22
binlog_do_db = mboxgroup23
binlog_do_db = mboxgroup24
binlog_do_db = mboxgroup25
binlog_do_db = mboxgroup26
binlog_do_db = mboxgroup27
binlog_do_db = mboxgroup28
binlog_do_db = mboxgroup29
binlog_do_db = mboxgroup30
binlog_do_db = mboxgroup31
binlog_do_db = mboxgroup32
binlog_do_db = mboxgroup33
binlog_do_db = mboxgroup34
binlog_do_db = mboxgroup35
binlog_do_db = mboxgroup36
binlog_do_db = mboxgroup37
binlog_do_db = mboxgroup38
binlog_do_db = mboxgroup39
binlog_do_db = mboxgroup40
binlog_do_db = mboxgroup41
binlog_do_db = mboxgroup42
binlog_do_db = mboxgroup43
binlog_do_db = mboxgroup44
binlog_do_db = mboxgroup45
binlog_do_db = mboxgroup46
binlog_do_db = mboxgroup47
binlog_do_db = mboxgroup48
binlog_do_db = mboxgroup49
binlog_do_db = mboxgroup50
binlog_do_db = mboxgroup51
binlog_do_db = mboxgroup52
binlog_do_db = mboxgroup53
binlog_do_db = mboxgroup54
binlog_do_db = mboxgroup55
binlog_do_db = mboxgroup56
binlog_do_db = mboxgroup57
binlog_do_db = mboxgroup58
binlog_do_db = mboxgroup59
binlog_do_db = mboxgroup60
binlog_do_db = mboxgroup61
binlog_do_db = mboxgroup62
binlog_do_db = mboxgroup63
binlog_do_db = mboxgroup64
binlog_do_db = mboxgroup65
binlog_do_db = mboxgroup66
binlog_do_db = mboxgroup67
binlog_do_db = mboxgroup68
binlog_do_db = mboxgroup69
binlog_do_db = mboxgroup70
binlog_do_db = mboxgroup71
binlog_do_db = mboxgroup72
binlog_do_db = mboxgroup73
binlog_do_db = mboxgroup74
binlog_do_db = mboxgroup75
binlog_do_db = mboxgroup76
binlog_do_db = mboxgroup77
binlog_do_db = mboxgroup78
binlog_do_db = mboxgroup79
binlog_do_db = mboxgroup80
binlog_do_db = mboxgroup81
binlog_do_db = mboxgroup82
binlog_do_db = mboxgroup83
binlog_do_db = mboxgroup84
binlog_do_db = mboxgroup85
binlog_do_db = mboxgroup86
binlog_do_db = mboxgroup87
binlog_do_db = mboxgroup88
binlog_do_db = mboxgroup89
binlog_do_db = mboxgroup90
binlog_do_db = mboxgroup91
binlog_do_db = mboxgroup92
binlog_do_db = mboxgroup93
binlog_do_db = mboxgroup94
binlog_do_db = mboxgroup95
binlog_do_db = mboxgroup96
binlog_do_db = mboxgroup97
binlog_do_db = mboxgroup98
binlog_do_db = mboxgroup99
binlog_do_db = mboxgroup100
binlog_format = row
```

**Comment below entry in `/opt/zimbra/conf/my.cnf`**

`bind-address   = 127.0.0.1`


**Restart MySQL**
``` bash
$ su - zimbra
$ mysql.server restart
```

**Master Server 2 (uma-2 10.0.0.63)**

Edit `/opt/zimbra/conf/my.cnf` and add following:

``` bash
server-id = 2
log_bin = /opt/zimbra/log/mysql-bin.log
binlog_do_db = backup
binlog_do_db = chat
binlog_do_db = information_schema
binlog_do_db = mysql
binlog_do_db = performance_schema
binlog_do_db = test
binlog_do_db = zimbra
binlog_do_db = mboxgroup1
binlog_do_db = mboxgroup2
binlog_do_db = mboxgroup3
binlog_do_db = mboxgroup4
binlog_do_db = mboxgroup5
binlog_do_db = mboxgroup6
binlog_do_db = mboxgroup7
binlog_do_db = mboxgroup8
binlog_do_db = mboxgroup9
binlog_do_db = mboxgroup10
binlog_do_db = mboxgroup11
binlog_do_db = mboxgroup12
binlog_do_db = mboxgroup13
binlog_do_db = mboxgroup14
binlog_do_db = mboxgroup15
binlog_do_db = mboxgroup16
binlog_do_db = mboxgroup17
binlog_do_db = mboxgroup18
binlog_do_db = mboxgroup19
binlog_do_db = mboxgroup20
binlog_do_db = mboxgroup21
binlog_do_db = mboxgroup22
binlog_do_db = mboxgroup23
binlog_do_db = mboxgroup24
binlog_do_db = mboxgroup25
binlog_do_db = mboxgroup26
binlog_do_db = mboxgroup27
binlog_do_db = mboxgroup28
binlog_do_db = mboxgroup29
binlog_do_db = mboxgroup30
binlog_do_db = mboxgroup31
binlog_do_db = mboxgroup32
binlog_do_db = mboxgroup33
binlog_do_db = mboxgroup34
binlog_do_db = mboxgroup35
binlog_do_db = mboxgroup36
binlog_do_db = mboxgroup37
binlog_do_db = mboxgroup38
binlog_do_db = mboxgroup39
binlog_do_db = mboxgroup40
binlog_do_db = mboxgroup41
binlog_do_db = mboxgroup42
binlog_do_db = mboxgroup43
binlog_do_db = mboxgroup44
binlog_do_db = mboxgroup45
binlog_do_db = mboxgroup46
binlog_do_db = mboxgroup47
binlog_do_db = mboxgroup48
binlog_do_db = mboxgroup49
binlog_do_db = mboxgroup50
binlog_do_db = mboxgroup51
binlog_do_db = mboxgroup52
binlog_do_db = mboxgroup53
binlog_do_db = mboxgroup54
binlog_do_db = mboxgroup55
binlog_do_db = mboxgroup56
binlog_do_db = mboxgroup57
binlog_do_db = mboxgroup58
binlog_do_db = mboxgroup59
binlog_do_db = mboxgroup60
binlog_do_db = mboxgroup61
binlog_do_db = mboxgroup62
binlog_do_db = mboxgroup63
binlog_do_db = mboxgroup64
binlog_do_db = mboxgroup65
binlog_do_db = mboxgroup66
binlog_do_db = mboxgroup67
binlog_do_db = mboxgroup68
binlog_do_db = mboxgroup69
binlog_do_db = mboxgroup70
binlog_do_db = mboxgroup71
binlog_do_db = mboxgroup72
binlog_do_db = mboxgroup73
binlog_do_db = mboxgroup74
binlog_do_db = mboxgroup75
binlog_do_db = mboxgroup76
binlog_do_db = mboxgroup77
binlog_do_db = mboxgroup78
binlog_do_db = mboxgroup79
binlog_do_db = mboxgroup80
binlog_do_db = mboxgroup81
binlog_do_db = mboxgroup82
binlog_do_db = mboxgroup83
binlog_do_db = mboxgroup84
binlog_do_db = mboxgroup85
binlog_do_db = mboxgroup86
binlog_do_db = mboxgroup87
binlog_do_db = mboxgroup88
binlog_do_db = mboxgroup89
binlog_do_db = mboxgroup90
binlog_do_db = mboxgroup91
binlog_do_db = mboxgroup92
binlog_do_db = mboxgroup93
binlog_do_db = mboxgroup94
binlog_do_db = mboxgroup95
binlog_do_db = mboxgroup96
binlog_do_db = mboxgroup97
binlog_do_db = mboxgroup98
binlog_do_db = mboxgroup99
binlog_do_db = mboxgroup100
binlog_format = row

```

**Comment below entry in `/opt/zimbra/conf/my.cnf`**

`bind-address   = 127.0.0.1`


**Restart MySQL**

``` bash
$ su - zimbra
$ mysql.server restart
```

**Create a user give necessary permissions on both nodes**

``` bash
$ su - zimbra
$ mysql
$ create user 'zmreplicator'@'%' identified by 'test123';
$ grant replication slave on *.* to 'zmreplicator'@'%';
$ FLUSH PRIVILEGES;
```

**Get the master server details of both nodes(uma-1 & uma-2)**

**on uma-1**

``` bash
$ su - zimbra
$ mysql
$ show master status;
| File             | Position | Binlog_Do_DB | Binlog_Ignore_DB |
| mysql-bin.000011 |  3317279 | backup,chat,information_schema,mysql,performance_schema,test,zimbra,mboxgroup1,mboxgroup2,mboxgroup3,mboxgroup4,mboxgroup5,mboxgroup6,mboxgroup7,mboxgroup8,mboxgroup9,mboxgroup10,mboxgroup11,mboxgroup12,mboxgroup13,mboxgroup14,mboxgroup15,mboxgroup16,mboxgroup17,mboxgroup18,mboxgroup19,mboxgroup20,mboxgroup21,mboxgroup22,mboxgroup23,mboxgroup24,mboxgroup25,mboxgroup26,mboxgroup27,mboxgroup28,mboxgroup29,mboxgroup30,mboxgroup31,mboxgroup32,mboxgroup33,mboxgroup34,mboxgroup35,mboxgroup36,mboxgroup37,mboxgroup38,mboxgroup39,mboxgroup40,mboxgroup41,mboxgroup42,mboxgroup43,mboxgroup44,mboxgroup45,mboxgroup46,mboxgroup47,mboxgroup48,mboxgroup49,mboxgroup50,mboxgroup51,mboxgroup52,mboxgroup53,mboxgroup54,mboxgroup55,mboxgroup56,mboxgroup57,mboxgroup58,mboxgroup59,mboxgroup60,mboxgroup61,mboxgroup62,mboxgroup63,mboxgroup64,mboxgroup65,mboxgroup66,mboxgroup67,mboxgroup68,mboxgroup69,mboxgroup70,mboxgroup71,mboxgroup72,mboxgroup73,mboxgroup74,mboxgroup75,mboxgroup76,mboxgroup77,mboxgroup78,mboxgroup79,mboxgroup80,mboxgroup81,mboxgroup82,mboxgroup83,mboxgroup84,mboxgroup85,mboxgroup86,mboxgroup87,mboxgroup88,mboxgroup89,mboxgroup90,mboxgroup91,mboxgroup92,mboxgroup93,mboxgroup94,mboxgroup95,mboxgroup96,mboxgroup97,mboxgroup98,mboxgroup99,mboxgroup100 |

```

**on uma-2**

``` bash
$ su - zimbra
$ mysql
$ show master status;
| File             | Position | Binlog_Do_DB
| mysql-bin.000009 |      327 | backup,chat,information_schema,mysql,performance_schema,test,zimbra,mboxgroup1,mboxgroup2,mboxgroup3,mboxgroup4,mboxgroup5,mboxgroup6,mboxgroup7,mboxgroup8,mboxgroup9,mboxgroup10,mboxgroup11,mboxgroup12,mboxgroup13,mboxgroup14,mboxgroup15,mboxgroup16,mboxgroup17,mboxgroup18,mboxgroup19,mboxgroup20,mboxgroup21,mboxgroup22,mboxgroup23,mboxgroup24,mboxgroup25,mboxgroup26,mboxgroup27,mboxgroup28,mboxgroup29,mboxgroup30,mboxgroup31,mboxgroup32,mboxgroup33,mboxgroup34,mboxgroup35,mboxgroup36,mboxgroup37,mboxgroup38,mboxgroup39,mboxgroup40,mboxgroup41,mboxgroup42,mboxgroup43,mboxgroup44,mboxgroup45,mboxgroup46,mboxgroup47,mboxgroup48,mboxgroup49,mboxgroup50,mboxgroup51,mboxgroup52,mboxgroup53,mboxgroup54,mboxgroup55,mboxgroup56,mboxgroup57,mboxgroup58,mboxgroup59,mboxgroup60,mboxgroup61,mboxgroup62,mboxgroup63,mboxgroup64,mboxgroup65,mboxgroup66,mboxgroup67,mboxgroup68,mboxgroup69,mboxgroup70,mboxgroup71,mboxgroup72,mboxgroup73,mboxgroup74,mboxgroup75,mboxgroup76,mboxgroup77,mboxgroup78,mboxgroup79,mboxgroup80,mboxgroup81,mboxgroup82,mboxgroup83,mboxgroup84,mboxgroup85,mboxgroup86,mboxgroup87,mboxgroup88,mboxgroup89,mboxgroup90,mboxgroup91,mboxgroup92,mboxgroup93,mboxgroup94,mboxgroup95,mboxgroup96,mboxgroup97,mboxgroup98,mboxgroup99,mboxgroup100
```


**Start Slave Threads on both nodes (uma-1 & uma-2)**

Replace `MASTER_LOG_FILE`, `MASTER_LOG_POS` with details we got in above steps

**on uma-1**

``` bash
$ su - zimbra
$ mysql
$ stop slave; 
$ CHANGE MASTER TO MASTER_HOST = '10.0.0.63', MASTER_USER = 'zmreplicator', MASTER_PASSWORD = 'test123', MASTER_PORT = 7306, MASTER_LOG_FILE = 'mysql-bin.000009', MASTER_LOG_POS = 327; 
$ start slave;
```

**on uma-2**

``` bash
$ su - zimbra
$ mysql
$ stop slave; 
$ CHANGE MASTER TO MASTER_HOST = '10.0.0.62', MASTER_USER = 'zmreplicator', MASTER_PASSWORD = 'test123', MASTER_PORT = 7306, MASTER_LOG_FILE = 'mysql-bin.000011', MASTER_LOG_POS = 3317279; 
$ start slave;
```

Check mysql log `/opt/zimbra/log/mysql_error.log` on both nodes 
We should see like below 

``` bash
[Note] Slave SQL thread initialized, starting replication in log 'mysql-bin.000010' at position 327, relay log './mysql-relay-bin.000028' position: 615
[Note] Slave I/O thread: connected to master 'zmreplicator@10.0.0.62:7306',replication started in log 'mysql-bin.000010' at position 327
```

**Check Cluster Status**

`$ pcs status`

``` bash
Cluster name: zimbra
Stack: corosync
Current DC: 10.0.0.63 (version 1.1.14-70404b0) - partition with quorum
2 nodes and 6 resources configured

Online: [ 10.0.0.62 10.0.0.63 ]

Full list of resources:

 Master/Slave Set: DrbdDataClone [DrbdData]
     Masters: [ 10.0.0.62 ]
     Slaves: [ 10.0.0.63 ]
 DrbdFS	(ocf::heartbeat:Filesystem):	Started 10.0.0.62
 Cluster_VIP	(ocf::heartbeat:IPaddr2):	Started 10.0.0.62
 Clone Set: svczimbra-clone [svczimbra]
     Started: [ 10.0.0.62 10.0.0.63 ]

PCSD Status:
  10.0.0.62: Online
  10.0.0.63: Online

Daemon Status:
  corosync: active/enabled
  pacemaker: active/enabled
  pcsd: active/enabled

```