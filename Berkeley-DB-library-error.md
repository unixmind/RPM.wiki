# How to fix "Berkeley DB library error"

You may experience this issue :
``` sh
[root@rpm_issue ~]# yum update
rpmdb: Thread/process 25650/140560949639072 failed: Thread died in Berkeley DB library
error: db3 error(-30974) from dbenv->failchk: DB_RUNRECOVERY: Fatal error, run database recovery
error: cannot open Packages index using db3 -  (-30974)
error: cannot open Packages database in /var/lib/rpm
CRITICAL:yum.main:
```
### Remove "DB" files
``` sh
[root@rpm_issue ~]# rm -f /var/lib/rpm/__db.*
```

### Rebuild the darabase
* Check the database :
``` sh
[root@rpm_issue ~]# db_verify /var/lib/rpm/Packages
db_verify: Page 11282: overflow item incomplete
db_verify: /var/lib/rpm/Packages: DB_VERIFY_BAD: Database verification failed
```
* Rebuild the database : 
``` sh
[root@rpm_issue ~]# rpm --rebuilddb
error: rpmdbNextIterator: skipping h#     970 region trailer: BAD, tag 1996488705 type 1996488705 offset -1996488705 count 1996488705
```
* Clean YUM cache :
``` sh
[root@rpm_issue ~]# yum clean all
Loaded plugins: fastestmirror
Cleaning repos: base extras openstack-mitaka updates
Cleaning up everything
Cleaning up list of fastest mirrors
```
### The database is back
``` sh
[root@rpm_issue ~]# ll /var/lib/rpm/__*
-rw-r--r--. 1 root root 286720 Jul 30 22:15 /var/lib/rpm/__db.001
-rw-r--r--. 1 root root  90112 Jul 30 22:15 /var/lib/rpm/__db.002
-rw-r--r--. 1 root root  57344 Jul 30 22:15 /var/lib/rpm/__db.003
```
_We are now able to apply the latest update_
``` sh
[root@rpm_issue ~]# yum -y update
```

