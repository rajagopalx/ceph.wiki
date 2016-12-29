**RADOS**

Reliable Autonomic Distributed Object Store. 

Everything in Ceph is stored in the form of objects, and the RADOS object store is responsible for storing these objects, irrespective of their data type.

**OSD**

Object Storage Device

In OSD, actual user data is stored and the same data is retrieved when a client issues a read operation.

**MON**

Ceph monitors

It track the health of the entire cluster by keeping a map of the cluster state, which includes OSD, MON, PG, and CRUSH maps.

**RBD**

RADOS block device or Ceph block device

It is a block storage, which can be mapped, formatted, and mounted just like any other disk to the server.

**RGW**

RADOS gateway or Ceph Object Gateway
 
It provides a RESTful API interface, which is compatible with Amazon S3 and OpenStack Swift. 

**CephFS**

Ceph File System

It offers a POSIX-compliant, distributed filesysttem of any size.

**MDS**

Ceph Metadata Server

It keeps track of file hierarchy and stores metadata only for CephFS.

**CRUSH**

Controlled Replication Under Scalable Hashing

Data distribution mechanism of Ceph

**PG**

Placement Groups

When a Ceph cluster receives requests for data storage, it splits into sections known
as placement groups. A placement group is a logical collection of objects that are replicated on OSDs to provide
reliability in a storage system.

`50 to 100 placement groups per OSD is recommended.`

PGP is the total number of placement groups for placement purposes. This should be equal to the total number of placement groups.