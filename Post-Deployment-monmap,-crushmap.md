Currently Below are the manual steps to be done after naanalstack deplolyment

**Delete the default pool:**

`ceph osd pool delete rbd rbd --yes-i-really-really-mean-it`

**Save MonMap for Future Reference:**

`ceph mon getmap -o monitor_map`

Other operations:

`monmaptool --print monitor_map` <br/>
`monmaptool –rm node2 monitor_map` - To Remove mon node <br/>
`monmaptool –add node3  192.168.122.76:6789 monitor_map` - To add mon node <br/>
`ceph-mon -i monitor_node –inject-monmap mon_map` <br/>
 

**Change Replication size based on no of nodes:**

`ceph osd pool set images size 1` or  `ceph osd pool set images size 2`

`ceph osd pool set volumes size 1` or  `ceph osd pool set images size 2`

`ceph osd pool set backups size 1` or  `ceph osd pool set images size 2`

**Change Crushmap in order to enable ssd and hdd backends:**

_Step 1: Find OSD numbers_

 `ceph osd tree`

```
ID WEIGHT  TYPE NAME              UP/DOWN REWEIGHT PRIMARY-AFFINITY 
-1 2.00000 root default                                             
-2 2.00000     host 192.168.30.80                                   
 0 1.00000         osd.0               up  1.00000          1.00000 
 1 1.00000         osd.1               up  1.00000          1.00000 
```
From Above, We can say that host 80 has osd 0 and osd 1. Log in to that host

**Step 2: Find SSD and HDD devices**

 `lshw -c disk`

```
  *-disk                  
       description: ATA Disk
       product: ST1000DM003-1ER1
       vendor: Seagate
       physical id: 0.0.0
       bus info: scsi@1:0.0.0
       logical name: /dev/sda
       version: HP51
       serial: Z4Y1FPEE
       size: 931GiB (1TB)
       capabilities: gpt-1.00 partitioned partitioned:gpt
       configuration: ansiversion=5 guid=c4c3024b-e240-43e1-82fc-49c569bffbbf sectorsize=4096
  *-disk
       description: ATA Disk
       product: ST1000DM003-1ER1
       vendor: Seagate
       physical id: 0.0.0
       bus info: scsi@2:0.0.0
       logical name: /dev/sdb
       version: CC45
       serial: Z4Y9XGRY
       size: 931GiB (1TB)
       capabilities: gpt-1.00 partitioned partitioned:gpt
       configuration: ansiversion=5 guid=47f5bea6-a332-4338-98ee-f33062b18f5a sectorsize=4096
  *-disk
       description: ATA Disk
       product: INTEL SSDSC2CW12
       physical id: 0.0.0
       bus info: scsi@3:0.0.0
       logical name: /dev/sdc
       version: 400i
       serial: CVCV221400ZR120BGN
       size: 111GiB (120GB)
       capabilities: gpt-1.00 partitioned partitioned:gpt
       configuration: ansiversion=5 guid=3b3af537-deb6-46c0-9c66-9008e88d5dfa sectorsize=512
```

From Above, We can find `/dev/sdb is HDD, /dev/sdc is SSD`

**Step 3: Find Device ID** 

`blkid`

```
/dev/sda2: UUID="fd39b9d8-3cb8-4bd5-9503-12cf1bddf2be" TYPE="swap" 
/dev/sda3: UUID="71f3aa72-c6e8-4012-b57c-9a367aa407fb" TYPE="ext4" 
/dev/sdb1: UUID="a3856965-00db-4e95-908d-274e9d61411d" TYPE="xfs" 
/dev/sdc1: UUID="21f311e3-26d1-4f65-b6ff-b24437190292" TYPE="xfs"
```

**Step 4: Find the mapping**


```
cat  /var/lib/ceph/osd/a3856965-00db-4e95-908d-274e9d61411d/whoami
0
osd 0 is in sdb which is harddisk
```

```
cat /var/lib/ceph/osd/21f311e3-26d1-4f65-b6ff-b24437190292/whoami
1
osd 1 is in sdc which is SSD
```

**Step 5 : Change Crush Map**

Get CRUSH map : `ceph osd getcrushmap -o naanal-crush-map`

DeCompile it:  `crushtool -d naanal-crush-map -o naanal-crush-map.txt`

`apt-get install vim`

Change naanal-crush-map.txt as below. 

volume pool mapped to ssd
backup pool mapped to hdd

```
# begin crush map
tunable choose_local_tries 0
tunable choose_local_fallback_tries 0
tunable choose_total_tries 50
tunable chooseleaf_descend_once 1
tunable straw_calc_version 1

# devices
device 0 osd.0
device 1 osd.1

# types
type 0 osd
type 1 host
type 2 chassis
type 3 rack
type 4 row
type 5 pdu
type 6 pod
type 7 room
type 8 datacenter
type 9 region
type 10 root
type 11 pool

# buckets
host 192.168.30.80 {
	id -2		# do not change unnecessarily
	# weight 2.000
	alg straw
	hash 0	# rjenkins1
	item osd.0 weight 1.000
	item osd.1 weight 1.000
}
root default {
	id -1		# do not change unnecessarily
	# weight 2.000
	alg straw
	hash 0	# rjenkins1
	item 192.168.30.80 weight 2.000
}

pool volumes {
	id -3		# do not change unnecessarily
	# weight 2.000
	alg straw
	hash 0	# rjenkins1
	item osd.1 weight 1.000
}
pool backups {
	id -4		# do not change unnecessarily
	# weight 2.000
	alg straw
	hash 0	# rjenkins1
	item osd.0 weight 1.000
}


# rules
rule replicated_ruleset {
	ruleset 0
	type replicated
	min_size 1
	max_size 10
	step take default
	step chooseleaf firstn 0 type host
	step emit
}
rule disks {
	ruleset 1
	type replicated
	min_size 1
	max_size 10
	step take default
	step chooseleaf firstn 0 type host
	step emit
}
rule volumes {
	ruleset 2
	type replicated
	min_size 1
	max_size 10
	step take volumes
	step choose firstn 0 type osd
	step emit
}
rule backups {
	ruleset 3
	type replicated
	min_size 1
	max_size 10
	step take backups
	step choose firstn 0 type osd
	step emit
}


# end crush map


```

Compile: `crushtool -c naanal-crush-map.txt -o naanal-crush-map`

Set New CRUSH Map: `ceph osd setcrushmap -i naanal-crush-map`

**Step 5 : Apply the Ruleset**

`ceph osd pool set images crush_ruleset 2` <br/>
`ceph osd pool set volumes crush_ruleset 2` <br/>
`ceph osd pool set backups crush_ruleset 3` <br/>

