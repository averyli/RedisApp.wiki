#集群名称
cluster.name: elasticsearch

#此节点的名称
node.name: "es-node1"

#存放索引等信息在磁盘上
node.data: true

#表示为master节点
node.master: true

#此节点是绑定一个Ipv4或Ipv6地址，可以是假的
network.bind_host: 192.168.1.103

#对外的Ip地址，用来和别的机器上的节点交流，这个Ip必须能被外网识别
network.publish_host: 192.168.1.103

#用于node-node间交流传输数据端口，也是客户端交流的数据端口
transport.tcp.port: 9300

#用http协议与其交流的端口
http.port: 9200

#节点间互相发现ping时所用超时时间
discovery.zen.ping.timeout: 120s

#需要发现的初始主节点集合，包括其自身
discovery.zen.ping.unicast.hosts: ["192.168.1.103:9300", "192.168.1.103:9301"]

windows上启动ElasticSearch
start elasticsearch.bat

安装head插件，提供elasticsearch可视化操作