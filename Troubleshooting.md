# 1. In Kolla, Ceph Failed to deploy.

     1. Make sure you correctly partioned disk

         parted /dev/sdb -s -- mklabel gpt mkpart KOLLA_CEPH_OSD_BOOTSTRAP 1 -1

     2. Make sure label is correctly set
   
        /sbin/udevadm info -q property -n sdb1 | grep PART

     3. Reboot node before install

# 2. In Kolla, Ceph Failed to redeploy.

      Follow "How to remove ceph from kolla guide" and restart node

# 3. After Redeploy images, volumes not get created



