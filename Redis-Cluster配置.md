windows版安装


一.   配置redis.windows.conf

#声明此节点为CLuster节点
cluster-enabled yes

#此节点加入集群后会生成nodes.6100.conf
cluster-config-file nodes-6100.conf
port 6100
bind 127.0.0.1

#redis log文件路径
logfile "6200.log"

#redis数据库数目,但是redis3.0后的 cluster只能够实用index 0
 databases 16 
 save 900 1
 save 300 10
 save 60 10000

#是否压缩rdb文件
 rdbcompression yes 
 dbfilename dump-6200.rdb

#进行AOF持久化配置，持久化时，若AOF和RDB都启用，先进行AOF，在进行RDB
 appendonly yes
 appendfilename "appendonly-6100.aof"

#appendfsync always，每次redis执行完命令，就行进行持久化

#每秒持久化一次
appendfsync everysec

#appendfsync no，从不主动去fsync，依赖于操作系统的写磁盘机制

#AOF重写，AOF文件最小64M
 auto-aof-rewrite-percentage 100
 auto-aof-rewrite-min-size 64mb
2.然后启动各个redis实例
redis-server redis.windows.conf
3.安装ruby
cd ruby/bin
gem install redis

4.redis-trib.rb在redis/src下，运行它需要ruby环境

5.ruby redis-trib.rb create --replicas 127.0.0.1:6100 127.0.0.1：6200 127.0.0.1：6300 127.0.0.1：6400 127.0.0.1：6500 127.0.0.1：6600

6.redis cluster至少6个节点，replicas设置每个住节点一个从节点

7.redis启动完毕


二.  node.conf

f96b282ab0bae8b74f11a517968abedd6d4edef1 127.0.0.1:6200 master - 0 1510331053592 2 connected 5461-10922
2c7ed157ff6aedf35ea0147a2c3d6810bcdc1615 127.0.0.1:6600 slave 39759eba5a4b0d22cf8228bd52d759cace113527 0 1510331054595 6 connected
cd1647fa994ecd2cdeb9f8c5a6aaec38891a6696 127.0.0.1:6500 slave f96b282ab0bae8b74f11a517968abedd6d4edef1 0 1510331055597 5 connected
39759eba5a4b0d22cf8228bd52d759cace113527 127.0.0.1:6300 master - 0 1510331051586 3 connected 10923-16383
9a4920b7a89ecf600fce1e4f66d3e34bf2f08de0 127.0.0.1:6100 myself,master - 0 0 1 connected 0-5460
68a74f86afc7a8e6b9c8a12107ffe29f757150c2 127.0.0.1:6400 slave 9a4920b7a89ecf600fce1e4f66d3e34bf2f08de0 0 1510331052587 4 connected
vars currentEpoch 6 lastVoteEpoch 0

此信息有create cluster后生成的信息，主要表明谁与谁为主从关系，且谁都在这个集群之内
