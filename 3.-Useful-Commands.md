`ceph -s` - To check Ceph Health

`rados lspools`  - To list all pools

`rados -p rbd ls` - To list of objects in a pool

`rados df` - To check the cluster utilization

**OSD Commands**

`ceph osd ls` - To check OSD ID

`ceph osd stat` - To check an OSD map and state

`ceph osd tree` - To check an OSD tree

`ceph osd dump` - To Check cluster's OSD map

`ceph osd crush dump` - To Check cluster's CRUSH map

**Monitor Commands**

`ceph mon stat`

`ceph mon_status`

`ceph mon dump` - To Check cluster's monitor map

**Map Commands**


`ceph pg dump` - To Check cluster's pg  map



`ceph mds dump` - To Check cluster's MDS map