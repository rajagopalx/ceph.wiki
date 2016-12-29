## Using Ceph Docker Deamon

In Three Node Setup:

node1: 192.168.30.105 has physical drive: /dev/sdb <br/>
node2: 192.168.30.112 has physical drive: /dev/sdb <br/>
node3: 192.168.30.113 has physical drive: /dev/sdb <br/>

**Step 1**

docker pull ceph/daemon:tag-build-master-jewel-ubuntu-14.04` on all nodes.

**Step 2:**

On Node 1, Start the ceph monitor

`docker run -d --net=host -v /etc/ceph:/etc/ceph -v /var/lib/ceph/:/var/lib/ceph/ -e MON_IP=192.168.30.115 -e CEPH_PUBLIC_NETWORK=192.168.30.0/24 ceph/daemon:tag-build-master-jewel-ubuntu-14.04 mon`

**Step 3:**

Copy the /etc/ceph folder on node1 to other nodes.

**Step 4:**

Starting Monitors on other nodes

On Node2 : `docker run -d --net=host -v /etc/ceph:/etc/ceph -v /var/lib/ceph/:/var/lib/ceph/ -e MON_IP=192.168.30.112 -e CEPH_PUBLIC_NETWORK=192.168.30.0/24 ceph/daemon:tag-build-master-jewel-ubuntu-14.04 mon`

On Node3 : `docker run -d --net=host -v /etc/ceph:/etc/ceph -v /var/lib/ceph/:/var/lib/ceph/ -e MON_IP=192.168.30.113 -e CEPH_PUBLIC_NETWORK=192.168.30.0/24 ceph/daemon:tag-build-master-jewel-ubuntu-14.04 mon`

**Step 5:**

In any one of the node you can check monitor Status using `ceph -s`. It must be in Error State now.

**Step 6:**

 Copy the /var/lib/ceph/bootstrap-osd folder on node1 to other nodes.

**Step 7:** Prepare Disks

On all nodes,

`docker run -d --net=host --pid=host --privileged=true -v /etc/ceph:/etc/ceph -v /var/lib/ceph/:/var/lib/ceph/ -v /dev/:/dev/ -e OSD_DEVICE=/dev/sdb -e OSD_FORCE_ZAP=1 -e OSD_TYPE=prepare ceph/daemon:tag-build-master-jewel-ubuntu-14.04 osd`

**Step 8:** Activate OSDs

`docker run -d --net=host --pid=host --privileged=true -v /etc/ceph:/etc/ceph -v /var/lib/ceph/:/var/lib/ceph/ -v /dev/:/dev/ -e OSD_DEVICE=/dev/sdb  -e OSD_TYPE=activate ceph/daemon:tag-build-master-jewel-ubuntu-14.04 osd`

Now Check Ceph Status