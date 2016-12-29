### Total PGs Calculation:

`Total PGs = (Total_number_of_OSD * 100) / max_replication_count`

This result must be rounded up to the nearest power of 2.

**Example:**

No of OSD: 3 <br/>
No of Replication Count: 3 <br/>

Total PGs = (3 * 100) / 3 = 100.  Nearest Power of 2 to 100 is 128. <br/>

So Total No of PGs is 128


### Total PGs per pool Calculation:

Total PGs = ((Total_number_of_OSD * 100) / max_replication_count) / pool count

This result must be rounded up to the nearest power of 2.

**Example:**

No of OSD: 3 <br/>
No of Replication Count: 3 <br/>
No of pools: 5 <br/>

Total PGs = ((3 * 100) / 3 ) / 5 = 100 / 5 = 20 .  Nearest Power of 2 to 20 is 32. <br/>

So Total No of PGs per pool is 32.

### Power of 2 Table:

`
2^0 	1 <br/>
2^1 	2 <br/>
2^2 	4 <br/>
2^3 	8 <br/>
2^4 	16 <br/>
2^5 	32 <br/>
2^6 	64 <br/>
2^7 	128 <br/>
2^8 	256 <br/>
2^9 	512 <br/>
2^10	1024 <br/>
2^11	2048 <br/>
2^12	4096 <br/>
2^13	8192 <br/>
2^14	16384 <br/>
2^15	32768 <br/>
2^16	65536 <br/>
2^17	131072 <br/>
2^18	262144 <br/>
2^19	524288 <br/>
2^20	1048576`<br/>