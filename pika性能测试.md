Welcome to the translation wiki!
1、环境配置
机器属性：40 Intel(R) Xeon(R) CPU E5-2630 v4 @ 2.20GHz、10C、64G、8T * 10 HDD，过保机器，创建时间：2022-06-28
Linux  内核版本：CentOS Linux release 7.4.1708 (Core)
Pika 版本：3.3.6
RocketDB：5.9
压测工具：memtier_benchmark
2、准备 Pika 环境
安装 redis-cli 工具
如果 redis-cli 工具已存在，可忽略此步骤：

yum install -y epel-release redis
​
安装 memtier_benchmark
安装依赖环境：

yum install -y autoconf automake make gcc-c++ libevent-devel.x86_64
yum install -y pcre-devel zlib-devel libmemcached-devel libevent-devel openssl-deve
​
安装 memtier_benchmark:

yum install -y autoconf automake make gcc-c++
yum install -y pcre-devel zlib-devel libevent-devel.i686 wget git
yum install libevent-devel

# 安装依赖
wget https://github.com/libevent/libevent/releases/download/release-2.0.22-stable/libevent-2.0.22-stable.tar.gz
tar xvzf libevent-2.0.22-stable.tar.gz
cd libevent-2.0.22-stable
./configure
make && make install


# 安装 memtier_benchmark
git clone https://github.com/RedisLabs/memtier_benchmark.git
cd memtier_benchmark
autoreconf -ivf
./configure --prefix=/usr/data01/bin/memtier
make && make install
make && make install
echo "export PATH=/usr/data01/bin/memtier/bin:\${PATH}" >> /etc/profile
source /etc/profile
​
设置环境变量：

$ export PKG_CONFIG_PATH=/usr/local/lib/pkgconfig:${PKG_CONFIG_PATH}
​
安装 Pika 3.3.6
查看 Pika 版本：

yum list | grep pika
​
image.png
安装 Pika 3.3.6 版本，安装后，Pika 的目录在 /usr/local/pika336 里面：

yum install -y addops-pika336.x86_64
​
启动 Pika master
创建 Pika master 节点的配置文件：

cd /usr/local/pika336 
vi conf/pika-master.conf
配置文件内容为：

# Pika port
port : 9221
# Thread Number
thread-num : 6
# Thread Pool Size
thread-pool-size : 6
# Sync Thread Number
sync-thread-num : 6
# Pika log path
log-path :  /data01/pika25885/log/
# Pika db path
db-path :  /data01/pika25885/db/
# Pika write-buffer-size
write-buffer-size : 268435456
# size of one block in arena memory allocation.
# If <= 0, a proper value is automatically calculated
# (usually 1/8 of writer-buffer-size, rounded up to a multiple of 4KB)
arena-block-size :
# Pika timeout
timeout : 60
# Requirepass
requirepass :
# Masterauth
masterauth :
# Userpass
userpass :
# User Blacklist
userblacklist :
# if this option is set to 'classic', that means pika support multiple DB, in
# this mode, option databases enable
# if this option is set to 'sharding', that means pika support multiple Table, you
# can specify slot num for each table, in this mode, option default-slot-num enable
# Pika instance mode [classic | sharding]
instance-mode : classic
# Set the number of databases. The default database is DB 0, you can select
# a different one on a per-connection basis using SELECT <dbid> where
# dbid is a number between 0 and 'databases' - 1, limited in [1, 8]
databases : 1
# default slot number each table in sharding mode
default-slot-num : 1024
# replication num defines how many followers in a single raft group, only [0, 1, 2, 3, 4] is valid
replication-num : 0
# consensus level defines how many confirms does leader get, before commit this log to client,
#                 only [0, ...replicaiton-num] is valid
consensus-level : 0
# Dump Prefix
dump-prefix :
# daemonize  [yes | no]
daemonize : yes
# Dump Path
dump-path :  /data01/pika25885/dump/
# Expire-dump-days
dump-expire : 0
# pidfile Path
pidfile : ./pika-local.pid
# Max Connection
maxclients : 20000
# the per file size of sst to compact, default is 20M
target-file-size-base : 20971520
# Expire-logs-days
expire-logs-days : 7
# Expire-logs-nums
expire-logs-nums : 10
# Root-connection-num
root-connection-num : 2
# Slowlog-write-errorlog
slowlog-write-errorlog : no
# Slowlog-log-slower-than
slowlog-log-slower-than : 10000
# Slowlog-max-len
slowlog-max-len : 128
# Pika db sync path
db-sync-path : ./dbsync/
# db sync speed(MB) max is set to 1024MB, min is set to 0, and if below 0 or above 1024, the value will be adjust to 1024
db-sync-speed : -1
# The slave priority
slave-priority : 100
# network interface
#network-interface : eth1
# replication
#slaveof : master-ip:master-port

# CronTask, format 1: start-end/ratio, like 02-04/60, pika will check to schedule compaction between 2 to 4 o'clock everyday
#                   if the freesize/disksize > 60%.
#           format 2: week/start-end/ratio, like 3/02-04/60, pika will check to schedule compaction between 2 to 4 o'clock
#                   every wednesday, if the freesize/disksize > 60%.
#           NOTICE: if compact-interval is set, compact-cron will be mask and disable.
#
#compact-cron : 3/02-04/60

# Compact-interval, format: interval/ratio, like 6/60, pika will check to schedule compaction every 6 hours,
#                           if the freesize/disksize > 60%. NOTICE:compact-interval is prior than compact-cron;
#compact-interval :

# the size of flow control window while sync binlog between master and slave.Default is 9000 and the maximum is 90000.
sync-window-size : 9000
# max value of connection read buffer size: configurable value 67108864(64MB) or 268435456(256MB) or 536870912(512MB)
#                                           default value is 268435456(256MB)
#                                           NOTICE: master and slave should share exactly the same value
max-conn-rbuf-size : 268435456


###################
## Critical Settings
###################
# write_binlog  [yes | no]
write-binlog : yes
# binlog file size: default is 100M,  limited in [1K, 2G]
binlog-file-size : 104857600
# Automatically triggers a small compaction according statistics
# Use the cache to store up to 'max-cache-statistic-keys' keys
# if 'max-cache-statistic-keys' set to '0', that means turn off the statistics function
# it also doesn't automatically trigger a small compact feature
max-cache-statistic-keys : 0
# When 'delete' or 'overwrite' a specific multi-data structure key 'small-compaction-threshold' times,
# a small compact is triggered automatically, default is 5000, limited in [1, 100000]
small-compaction-threshold : 5000
# If the total size of all live memtables of all the DBs exceeds
# the limit, a flush will be triggered in the next DB to which the next write
# is issued.
max-write-buffer-size : 10737418240
# The maximum number of write buffers that are built up in memory for one ColumnFamily in DB.
# The default and the minimum number is 2, so that when 1 write buffer
# is being flushed to storage, new writes can continue to the other write buffer.
# If max-write-buffer-number > 3, writing will be slowed down
# if we are writing to the last write buffer allowed.
max-write-buffer-number : 2
# Limit some command response size, like Scan, Keys*
max-client-response-size : 1073741824
# Compression type supported [snappy, zlib, lz4, zstd]
compression : snappy
# max-background-flushes: default is 1, limited in [1, 4]
max-background-flushes : 1
# max-background-compactions: default is 2, limited in [1, 8]
max-background-compactions : 2
# maximum value of Rocksdb cached open file descriptors
max-cache-files : 5000
# max_bytes_for_level_multiplier: default is 10, you can change it to 5
max-bytes-for-level-multiplier : 10
# BlockBasedTable block_size, default 4k
# block-size: 4096
# block LRU cache, default 8M, 0 to disable
# block-cache: 8388608
# whether the block cache is shared among the RocksDB instances, default is per CF
# share-block-cache: no
# whether or not index and filter blocks is stored in block cache
# cache-index-and-filter-blocks: no
# when set to yes, bloomfilter of the last level will not be built
# optimize-filters-for-hits: no
# https://github.com/facebook/rocksdb/wiki/Leveled-Compaction#levels-target-size
# level-compaction-dynamic-level-bytes: no
启动 Pika master 节点：

./bin/pika -c ./conf/pika-master.conf
查看进程，确认 Pika master 已启动：

ps -aux | grep pika
image.png

启动 Pika slave
创建 Pika master 节点的配置文件：

cd /usr/local/pika336 
vi conf/pika-slave0.conf
配置文件内容为：

# Pika port
port : 9220
# Thread Number
thread-num : 40
# Thread Pool Size
thread-pool-size : 20
# Sync Thread Number
sync-thread-num : 6
# Pika log path
log-path :  /data01/pika25885/log-slave0/
# Pika db pah
db-path :  /data01/pika25885/db-slave0/
# Pika write-buffer-size
write-buffer-size : 268435456
# size of one block in arena memory allocation.
# If <= 0, a proper value is automatically calculated
# (usually 1/8 of writer-buffer-size, rounded up to a multiple of 4KB)
arena-block-size :
# Pika timeout
timeout : 60
# Requirepass
requirepass :
# Masterauth
masterauth :
# Userpass
userpass :
# User Blacklist
userblacklist :
# if this option is set to 'classic', that means pika support multiple DB, in
# this mode, option databases enable
# if this option is set to 'sharding', that means pika support multiple Table, you
# can specify slot num for each table, in this mode, option default-slot-num enable
# Pika instance mode [classic | sharding]
instance-mode : classic
# Set the number of databases. The default database is DB 0, you can select
# a different one on a per-connection basis using SELECT <dbid> where
# dbid is a number between 0 and 'databases' - 1, limited in [1, 8]
databases : 1
# default slot number each table in sharding mode
default-slot-num : 1024
# replication num defines how many followers in a single raft group, only [0, 1, 2, 3, 4] is valid
replication-num : 0
# consensus level defines how many confirms does leader get, before commit this log to client,
#                 only [0, ...replicaiton-num] is valid
consensus-level : 0
# Dump Prefix
dump-prefix :
# daemonize  [yes | no]
daemonize : yes
# Dump Path
dump-path :  /data01/pika25885/dump-slave0/
# Expire-dump-days
dump-expire : 0
# pidfile Path
pidfile : ./pika-slave0.pid
# Max Connection
maxclients : 20000
# the per file size of sst to compact, default is 20M
target-file-size-base : 20971520
# Expire-logs-days
expire-logs-days : 7
# Expire-logs-nums
expire-logs-nums : 10
# Root-connection-num
root-connection-num : 2
# Slowlog-write-errorlog
slowlog-write-errorlog : no
# Slowlog-log-slower-than
slowlog-log-slower-than : 10000
# Slowlog-max-len
slowlog-max-len : 128
# Pika db sync path
db-sync-path : ./dbsync-slave0/
# db sync speed(MB) max is set to 1024MB, min is set to 0, and if below 0 or above 1024, the value will be adjust to 1024
db-sync-speed : -1
# The slave priority
slave-priority : 100
# network interface
#network-interface : eth1
# replication
#slaveof : master-ip:master-port

# CronTask, format 1: start-end/ratio, like 02-04/60, pika will check to schedule compaction between 2 to 4 o'clock everyday
#                   if the freesize/disksize > 60%.
#           format 2: week/start-end/ratio, like 3/02-04/60, pika will check to schedule compaction between 2 to 4 o'clock
#                   every wednesday, if the freesize/disksize > 60%.
#           NOTICE: if compact-interval is set, compact-cron will be mask and disable.
#
#compact-cron : 3/02-04/60

# Compact-interval, format: interval/ratio, like 6/60, pika will check to schedule compaction every 6 hours,
#                           if the freesize/disksize > 60%. NOTICE:compact-interval is prior than compact-cron;
#compact-interval :

# the size of flow control window while sync binlog between master and slave.Default is 9000 and the maximum is 90000.
sync-window-size : 9000
# max value of connection read buffer size: configurable value 67108864(64MB) or 268435456(256MB) or 536870912(512MB)
#                                           default value is 268435456(256MB)
#                                           NOTICE: master and slave should share exactly the same value
max-conn-rbuf-size : 268435456

slaveof : 127.0.0.1:9221


###################
## Critical Settings
###################
# write_binlog  [yes | no]
write-binlog : yes
# binlog file size: default is 100M,  limited in [1K, 2G]
binlog-file-size : 104857600
# Automatically triggers a small compaction according statistics
# Use the cache to store up to 'max-cache-statistic-keys' keys
# if 'max-cache-statistic-keys' set to '0', that means turn off the statistics function
# it also doesn't automatically trigger a small compact feature
max-cache-statistic-keys : 0
# When 'delete' or 'overwrite' a specific multi-data structure key 'small-compaction-threshold' times,
# a small compact is triggered automatically, default is 5000, limited in [1, 100000]
small-compaction-threshold : 5000
# If the total size of all live memtables of all the DBs exceeds
# the limit, a flush will be triggered in the next DB to which the next write
# is issued.
max-write-buffer-size : 10737418240
# The maximum number of write buffers that are built up in memory for one ColumnFamily in DB.
# The default and the minimum number is 2, so that when 1 write buffer
# is being flushed to storage, new writes can continue to the other write buffer.
# If max-write-buffer-number > 3, writing will be slowed down
# if we are writing to the last write buffer allowed.
max-write-buffer-number : 2
# Limit some command response size, like Scan, Keys*
max-client-response-size : 1073741824
# Compression type supported [snappy, zlib, lz4, zstd]
compression : snappy
# max-background-flushes: default is 1, limited in [1, 4]
max-background-flushes : 1
# max-background-compactions: default is 2, limited in [1, 8]
max-background-compactions : 2
# maximum value of Rocksdb cached open file descriptors
max-cache-files : 5000
# max_bytes_for_level_multiplier: default is 10, you can change it to 5
max-bytes-for-level-multiplier : 10
# BlockBasedTable block_size, default 4k
# block-size: 4096
# block LRU cache, default 8M, 0 to disable
# block-cache: 8388608
# whether the block cache is shared among the RocksDB instances, default is per CF
# share-block-cache: no
# whether or not index and filter blocks is stored in block cache
# cache-index-and-filter-blocks: no
# when set to yes, bloomfilter of the last level will not be built
# optimize-filters-for-hits: no
# https://github.com/facebook/rocksdb/wiki/Leveled-Compaction#levels-target-size
# level-compaction-dynamic-level-bytes: no
启动 Pika master 节点：

./bin/pika -c ./conf/pika-slave0.conf
查看进程，确认 Pika master 已启动：

ps -aux | grep pika
image.png

压测
90G
数据量：90G
value长度：256字节

读OPS测试
启动 10 个客户端，每个客户端开启 20 个线程（经测试，20 个线程为最佳的选择），每个线程都向 Pika 服务器发送 50W 次读请求：

memtier_benchmark --server=10.174.22.210 --port=9221 --clients=10 --requests=500000 --data-size=32 --threads=20 --ratio=0:1 --select-db=0
测试结果如下。可以看到，这1亿次请求在 230 秒内全部处理完成 。计算得到，Pika 每秒可以处理 43.54 W次 GET 请求，50%的请求可以在 0.43 毫秒内处理完成，100% 请求在 1.207 毫秒内处理完成。

--select-db=0
Writing results to stdout
[RUN #1] Preparing benchmark client...
[RUN #1] Launching threads now...
[RUN #1 100%, 230 secs]  0 threads:   100000000 ops,  288894 (avg:  434347) ops/sec, 20.36MB/sec (avg: 30.61MB/sec),  0.69 (avg:  0.46) msec latency

20        Threads
10        Connections per thread
500000    Requests per client


ALL STATS
============================================================================================================================
Type         Ops/sec     Hits/sec   Misses/sec    Avg. Latency     p50 Latency     p99 Latency    p100 Latency       KB/sec
----------------------------------------------------------------------------------------------------------------------------
Sets            0.00          ---          ---             ---             ---             ---             ---         0.00
Gets       435428.81    435428.81         0.00         0.45932         0.43100         0.83100         1.20700     31419.03
Waits           0.00          ---          ---             ---             ---             ---             ---          ---
Totals     435428.81    435428.81         0.00         0.45932         0.43100         0.83100         1.20700     31419.03
写OPS测试
启动 10 个客户端，每个客户端开启 20 个线程（经测试，20 个线程为最佳的选择），每个线程都向 Pika 服务器发送 50W 次读请求：

memtier_benchmark --server=10.174.22.210 --port=9221 --clients=10 --requests=500000 --data-size=32 --threads=20 --ratio=1:0 --select-db=0
测试结果如下。可以看到，这1亿次请求在 824 秒内全部处理完成 。计算得到，Pika 每秒可以处理 12.1 W次 SET 请求，50%的请求可以在 2.06 毫秒内处理完成，100% 请求在 3.999 毫秒内处理完成。

 --select-db=0
Writing results to stdout
[RUN #1] Preparing benchmark client...
[RUN #1] Launching threads now...
[RUN #1 100%, 824 secs]  0 threads:   100000000 ops,  123580 (avg:  121246) ops/sec, 9.30MB/sec (avg: 9.12MB/sec),  1.62 (avg:  1.65) msec latency

20        Threads
10        Connections per thread
500000    Requests per client


ALL STATS
============================================================================================================================
Type         Ops/sec     Hits/sec   Misses/sec    Avg. Latency     p50 Latency     p99 Latency    p100 Latency       KB/sec
----------------------------------------------------------------------------------------------------------------------------
Sets       121091.09          ---          ---         1.64820         1.62300         2.06300         3.99900      9328.78
Gets            0.00         0.00         0.00             ---             ---             ---             ---         0.00
Waits           0.00          ---          ---             ---             ---             ---             ---          ---
Totals     121091.09         0.00         0.00         1.64820         1.62300         2.06300         3.99900      9328.78
读写各50% OPS测试
用不同的线程数量做测试，看看在读写 1:1 的情况下，PQS 情况，可以看出，线程在 13 的时候，性能比较好。
启动 10 个客户端，每个客户端开启 13 个线程，每个线程都向 Pika 服务器发送 50W 次读请求：

memtier_benchmark --server=10.174.22.210 --port=9221 --clients=10 --requests=500000 --data-size=32 --threads=13 --ratio=1:1 --select-db=0 --pipeline=0
测试结果如下。可以看到，这6500W次请求在 337 秒内全部处理完成 。计算得到，Pika 每秒可以处理 9.6 W次 SET 请求，50%的请求可以在 0.655 毫秒内处理完成，100% 请求在 1.399 毫秒内处理完成。

 --select-db=0
Writing results to stdout
[RUN #1] Preparing benchmark client...
[RUN #1] Launching threads now...
[RUN #1 100%, 337 secs]  0 threads:    65000000 ops,  194181 (avg:  192575) ops/sec, 14.15MB/sec (avg: 14.03MB/sec),  0.67 (avg:  0.67) msec latency

13        Threads
10        Connections per thread
500000    Requests per client


ALL STATS
============================================================================================================================
Type         Ops/sec     Hits/sec   Misses/sec    Avg. Latency     p50 Latency     p99 Latency    p100 Latency       KB/sec
----------------------------------------------------------------------------------------------------------------------------
Sets        95989.13          ---          ---         0.68752         0.67900         0.86300         1.46300      7394.92
Gets        95989.13     95989.13         0.00         0.66099         0.65500         0.82300         1.39900      6926.26
Waits           0.00          ---          ---             ---             ---             ---             ---          ---
Totals     191978.25     95989.13         0.00         0.67425         0.67100         0.84700         1.43100     14321.18
500G
数据量：523G
value长度：256字节

读OPS测试
启动 10 个客户端，每个客户端开启 20 个线程（经测试，20 个线程为最佳的选择），每个线程都向 Pika 服务器发送 50W 次读请求：

memtier_benchmark --server=10.146.78.36 --port=9221 --clients=10 --requests=500000 --data-size=32 --threads=20 --ratio=0:1 --select-db=0
测试结果如下。可以看到，这1亿次请求在 230 秒内全部处理完成 。计算得到，Pika 每秒可以处理 45.4 W次 GET 请求，50%的请求可以在 0.43 毫秒内处理完成，100% 请求在 1.75 毫秒内处理完成。

Writing results to stdout
[RUN #1] Preparing benchmark client...
[RUN #1] Launching threads now...
[RUN #1 100%, 221 secs]  0 threads:   100000000 ops,  459276 (avg:  450729) ops/sec, 17.71MB/sec (avg: 21.94MB/sec),  0.43 (avg:  0.44) msec latency

20        Threads
10        Connections per thread
500000    Requests per client


ALL STATS
============================================================================================================================
Type         Ops/sec     Hits/sec   Misses/sec    Avg. Latency     p50 Latency     p99 Latency   p99.9 Latency       KB/sec
----------------------------------------------------------------------------------------------------------------------------
Sets            0.00          ---          ---             ---             ---             ---             ---         0.00
Gets       454276.49    148891.85    305384.64         0.44264         0.40700         1.03100         1.75900     22639.29
Waits           0.00          ---          ---             ---             ---             ---             ---          ---
Totals     454276.49    148891.85    305384.64         0.44264         0.40700         1.03100         1.75900     22639.29

写OPS测试
启动 10 个客户端，每个客户端开启 20 个线程（经测试，20 个线程为最佳的选择），每个线程都向 Pika 服务器发送 50W 次读请求：

memtier_benchmark --server=10.146.78.36 --port=9221 --clients=10 --requests=500000 --data-size=32 --threads=20 --ratio=1:0 --select-db=0
测试结果如下。可以看到，这1亿次请求在 824 秒内全部处理完成 。计算得到，Pika 每秒可以处理 11.8 W次 SET 请求，50%的请求可以在 2.06 毫秒内处理完成，100% 请求在 3.375 毫秒内处理完成。

20        Threads
10        Connections per thread
500000    Requests per client


ALL STATS
============================================================================================================================
Type         Ops/sec     Hits/sec   Misses/sec    Avg. Latency     p50 Latency     p99 Latency   p99.9 Latency       KB/sec
----------------------------------------------------------------------------------------------------------------------------
Sets       118047.73          ---          ---         1.69450         1.67100         2.23900         3.37500      9094.32
Gets            0.00         0.00         0.00             ---             ---             ---             ---         0.00
Waits           0.00          ---          ---             ---             ---             ---             ---          ---
Totals     118047.73         0.00         0.00         1.69450         1.67100         2.23900         3.37500      9094.32
读写各50% OPS测试
用不同的线程数量做测试，看看在读写 1:1 的情况下，PQS 情况，可以看出，线程在 13 的时候，性能比较好。
启动 10 个客户端，每个客户端开启 13 个线程，每个线程都向 Pika 服务器发送 50W 次读请求：

memtier_benchmark --server=10.146.78.36 --port=9221 --clients=10 --requests=500000 --data-size=32 --threads=13 --ratio=1:1 --select-db=0
测试结果如下。可以看到，这6500W次请求在 337 秒内全部处理完成 。计算得到，Pika 每秒可以处理 9.7 W次 SET 请求，50%的请求可以在 0.75 毫秒内处理完成，100% 请求在 1.93 毫秒内处理完成。

Writing results to stdout
[RUN #1] Preparing benchmark client...
[RUN #1] Launching threads now...
[RUN #1 100%, 333 secs]  0 threads:    65000000 ops,  192928 (avg:  195161) ops/sec, 14.06MB/sec (avg: 14.22MB/sec),  0.67 (avg:  0.66) msec latency

13        Threads
10        Connections per thread
500000    Requests per client


ALL STATS
============================================================================================================================
Type         Ops/sec     Hits/sec   Misses/sec    Avg. Latency     p50 Latency     p99 Latency   p99.9 Latency       KB/sec
----------------------------------------------------------------------------------------------------------------------------
Sets        97570.23          ---          ---         0.75994         0.73500         1.23900         1.93500      7516.73
Gets        97570.23     97570.23         0.00         0.57060         0.56700         0.74300         1.47100      7040.35
Waits           0.00          ---          ---             ---             ---             ---             ---          ---
Totals     195140.46     97570.23         0.00         0.66527         0.63100         1.15100         1.75900     14557.08
其他指标（90G）
3.4.1 磁盘
image.png
如上图，12 和 34 期间都在造测试数据，可以看到磁盘的写入性能比较平稳。

3.4.2 CPU
image.png
如上图，12 和 34 期间都在造测试数据，可以看到CPU的占用情况在一定范围内，相对比较稳定。

3.4.3 内存
image.png
如上图，12 和 34 期间都在造测试数据，可以看到内存的占用情况在一定范围内，相对比较稳定。

4、结论
读请求的性能为 435428 OPS/秒
写请求的性能为 121091 OPS/秒
读写1:1的性能余约为 95989 OPS/秒