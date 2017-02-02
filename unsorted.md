Change Mode


ceph osd tier cache-mode volumes-cache forward

ceph osd tier cache-mode volumes-cache writeback



Flushing Cache


rados -p images-cache cache-flush-evict-all



ceph osd pool set volumes-cache hit_set_count 1
ceph osd pool set volumes-cache hit_set_period 300
ceph osd pool set volumes-cache target_max_bytes 70000000000
ceph osd pool set volumes-cache target_max_objects 100000
ceph osd pool set volumes-cache cache_min_flush_age 300
ceph osd pool set volumes-cache cache_min_evict_age 300
ceph osd pool set volumes-cache cache_target_dirty_ratio .6
ceph osd pool set volumes-cache cache_target_full_ratio .75