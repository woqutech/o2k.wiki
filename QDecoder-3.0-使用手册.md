# 关于QDecoder

## QDecoder简介

QDecoder是一款oracle日志解析软件，能够从oracle数据库读取在线日志文件和归档日志文件，解析出DDL和DML操作，输出binlog。

QDecoder支持按表过滤数据，只输出用户指定的表上的操作。

QDecoder支持多种输出目的地，可以把binlog输出到kafka, file或socket。用户根据需要，选取一种方式获取binlog。

QDecoder输出的binlog以ProtoBuf打包，和canal输出的binlog格式兼容，消费者可以轻松解包使用。

QDecoder由两大组件组成：
* **parser**: 读取oracle redo 日志，解析出DML和DDL操作，将解析结果交给assembler。
    - 一个parser解析一个oracle RAC节点的redo日志，RAC的多个节点，需要对应启动多个parser。
    - 若oracle的在线日志和归档日志都存储于ASM，parser可以远程读取日志文件。
    - 若oracle的在线日志或归档日志存储于本地文件系统，则parser必须部署到oracle节点上才能读取日志文件。
* **assembler**: 组装事务，序列化并输出binlog。

QDecoder的架构如下图所示：

![QDecoder arch](https://qplus-download.obs.cn-east-3.myhuaweicloud.com/client/qdecoder_arch.png)

## 使用限制

* 支持以下版本的oracle：
    - 10g
    - 11g
    - 12c~19c
* 只支持512字节的日志块（这是oracle默认的日志块大小）
* QDecoder保证最终数据一致性，并且不保证数据不重复，在以下场景下，解析的数据可能有重复：
    - QDecoder重启后，使用上一次保存的位点，可能会重复解析一部分日志。
* 以下情况，QDecoder会到源数据库反查数据，补全后镜像的所有列：
    - 有主键表的更新，如果更新了主键列，需要通过反查将所有列的后镜像数据补充完整。也就是说表tab1有id，name列，对于update tab1 set id=3 where id=2，对应的后镜像会包含有id和name两个字段的值。
    - 对于无主键表，如果用户配置了自定义的键，当自定义键的列更新时，需要反查业补全后镜像的所有列。
    - 更新row chain或row migration时，需要反查获取后镜像的所有列。
* QDecoder默认不解析blob字段，如果需要解析blob字段，请在assembler.conf中设置参数：
    - max_lob_size = 32768 ; 输出不大于32K的lob
    - 目前只支持oracle 10g,11g。
* QDecoder启动时从源数据库加载当前的表定义信息。如果解析归档日志，有可能和当前的表定义不一致。

## 性能测试报告

### 测试环境

* oracle database: 11g, 2节点RAC， 沃趣QData一体机。
* RAC节点1: 
    - 10.10.150.9
    - CPU: 2 CPU * 24 core/CPU * 2 threads/core = 96 threads, 2.3GHz
    - RAM: 600GB
    - disk: SSD
    - network: 10Gbps
* RAC节点2: 
    - 10.10.150.10
    - 其它配置和节点1相同
* 运行QDecoder的机器:
    - 10.10.98.234
    - CPU: 2 CPU * 18 core/CPU * 2 threads/core = 72 threads, 3.2GHz
    - RAM: 128GB
    - disk: ssd
    - network: 10Gbps

### 测试结果

* swingbench TPCC

日志类型   | TPS(W)  | RPS(W)  | 日志消耗 <br> (MB/s) | 备注
---------|---------|---------|--------|------------------
双节点更新 ||||
归档      | 5.5     | 21     | 205     | 
在线      | 5.5     | 21     | 200     |
单节点更新 ||||
归档      | 3.5     | 13     | 130     |
在线      | 3.5     | 13     | 130     |

* HammerDB TPCC

日志类型 |  TPS(W)  | RPS(W)  | 日志消耗 <br> (MB/s) | 备注
--------|---------|---------|--------|------------------
双节点更新 ||||
归档     | 3.2     | 19     | 250     | 
在线     | 3.0     | 18     | 240     | 
单节点更新 ||||
归档      | 1.6     | 9     | 130     |
在线      | 1.5     | 8.5    | 120     |


## QDecoder 3.0 Release Note

* 解析日志文件的性能提升到200MB/s。
* parser无状态运行。
* 支持在本地文件或kafka存储和恢复LLT(long lived transaction)，以向前推进解析位点。
* 支持在本地文件或zookeeper存储解析位点。
* 支持binlog输出到kafka和socket。
* 支持从本地文件或zookeeper加载配置信息。

# 快速上手

QDecoder非常容易上手，只须简单配置，就可以开始工作。主要配置有：
* 源端oracle数据库配置：数据库名，用户名，密码，ASM帐号和密码
* 需要解析的表名，如：qdecoder.t1,qdecoder.t2
* 输出目的地：kafka,socket或file

## 在docker容器中运行QDecoder

执行如下命令，启动QDecoder，通过交互方式配置并运行QDecoder：
```
docker run -it --name=qdecoder -p 9191:9191 -p 9092:9092 --pull  always registry.cn-hangzhou.aliyuncs.com/woqutech/qdecoder
```

下图演示了QDecoder的启动和配置过程：
![QDecoder运行示例](https://qplus-download.obs.cn-east-3.myhuaweicloud.com/client/qdecoder-docker-demo-kafka.gif)

更多信息，请参考[https://hub.docker.com/r/woqutech/qdecoder]

## 在主机上运行QDecoder

### 安装部署

* 将QDecoder解压到/app/qdecoder
```
mkdir /app/
cd /app
tar xzvf qdecoder-3.0.3-2.el7.x86_64.tar.gz
tar xzvf qdecoder-oracle-lib-19.13.tar.gz
```
* 设置LD_LIBRARY_PATH
```
export LD_LIBRARY_PATH=/app/qdecoder/lib:/app/qdecoder/lib/oracle:$LD_LIBRARY_PATH
```

### 运行QDecoder
```
/app/qdecoder/bin/startup.sh
```
按照提示配置和运行QDecoder即可。

## 使用binlogdump工具查看binlog

* 如果binlog输出到kafka，可以用binlogdumpK读取并查看binlog:
```
/app/qdecoder/bin/binlogdumpK -b 127.0.0.1:9092 -s qdecoder
```
其中-b指定kafka bootstrap.server， -s指定schema name，该示例读取qdecoder这个schema下所有table的binlog。
* 如果binlog输出到socket，可以用binlogdumpS读取并查看binlog:
```
/app/qdecoder/bin/binlogdumpS -a 127.0.0.1:9191
```
其中-a指定binlog server的地址和端口

## 撰写程序消费binlog

请参考[https://github.com/woqutech/qdecoder],基中：
* JBinlogDump: java程序读取并反序列化binlog
    - JBinlogDumpK: 从kafka读取binlog
    - JBinlogDumpS: 从socket读取binlog
* binlogdump: C++程序读取并反序列化binlog
    - binlogdumpK: 从kafka读取binlog
    - binlogdumpS: 从socket读取binlog

## QDAdm设置和获取配置

QDecoder提供了一个命令行配置管理工具qdcadm，可以在运行时查看或更新QDecoder的一些配置。如：
```
/app/qdecoder/bin/qdcadm 127.0.0.1:9193 qdecoder list
/app/qdecoder/bin/qdcadm 127.0.0.1:9193 qdecoder get_conf binlog.output.dest
```
其中第一个参数： 127.0.0.1:9193为QDecoder AdmServer的地址和端口，第二个参数为AdmServer设置的密码，后面是发送给AdmServer的实际命令和参数。

更多使用方法，请参考QDAdm使用手册。

## FAQ

### TODO:

# 配置参考手册

运行/app/qdecoder/bin/startup.sh后，会在/app/qdecoder/defaultapp/下生成配置文件：
```
basic.conf
filter.conf
uniquekey.conf
assembler/assembler.conf
parser/logthread1/parser.conf
parser/logthread2/parser.conf
```
其中：
* basic.conf是公共配置，parser和assembler都会读取
* assembler/assembler.conf: 是assembler的配置文件
* parser/logthreadN/parser.conf：是parser的配置文件，根据RAC实例数，每个parser都有自己的配置。
* filter.conf：配置要解析的表，如qdecoder.t1,qbench.t2，表名要用schemaname.tablename,多个表之间用逗号分隔。
* uniquekey.conf：对于无主键表，可以指定某些列为主键，下游消费者将以此来唯一识别一行数据。

## basic.conf中的主要配置
```
# RAC
cluster_database=TRUE
# RAC节点数
cluster_database_instances=2
# 源数据库连接信息
orausers.dic_password=pwd_of_user_qdecoder
orausers.dic_username=qdecoder
orausers.dic_dbname=(DESCRIPTION= (ENABLE=BROKEN)(LOAD_BALANCE=OFF) (FAILOVER=ON) (ADDRESS_LIST=(ADDRESS=(PROTOCOL=TCP)(HOST=10.10.90.27)(PORT=1521))(ADDRESS=(PROTOCOL=TCP)(HOST=10.10.90.34)(PORT=1521)))(CONNECT_DATA= (SERVICE_NAME=orcl) (SERVER=DEDICATED) (FAILOVER_MODE= (TYPE=SELECT) (METHOD=BASIC) (RETRIES=60) (DELAY=5))))
# ASM连接信息
orausers.asm_username=oracle
orausers.asm_password=pwd_of_asm
orausers.asm_dbname=(DESCRIPTION= (ENABLE=BROKEN)(LOAD_BALANCE=OFF) (FAILOVER=ON) (ADDRESS_LIST=(ADDRESS=(PROTOCOL=TCP)(HOST=10.10.90.27)(PORT=1521))(ADDRESS=(PROTOCOL=TCP)(HOST=10.10.90.34)(PORT=1521)))(CONNECT_DATA= (SERVICE_NAME=+ASM) (SERVER=DEDICATED) (FAILOVER_MODE= (TYPE=SELECT) (METHOD=BASIC) (RETRIES=60) (DELAY=5))))
# oralce的密码未加密
password_encrypt=no
```

## assembler.conf中的主要配置
```
# 预处理事务队列长度
assembler.msg_queue_length=8192

# 若数据库字符编码为GBK,则要转成UTF-8
binlog.transcoding=0
binlog.srcencoding=GBK
binlog.convertmode=OS

# binlog输出到哪里：kafka|socket|file
binlog.output.dest=file
binlog.output.kafka_addr=

# binlog文件
binlog.filesize=1073741824
binlog.logposfile=data/.binlog.write.pos
binlog.outputpath=data/output
binlog.reservetime=7

# binlog server地址和端口，若binlog输出到file或socket，消费者将从这里读取binlog
binlog.local_addr=0.0.0.0
binlog.local_port=9191

# 一个事务占用的内存超过该值，将写入文件，以节省内存
common.trans_limited_memory=50

# assembler和parser通信端口
ipinfo.local_addr=0.0.0.0
ipinfo.local_port=9192

# 是否解析DDL/DML
isexecutedml=1
isexecuteddl=1
exitwhenddlerr=1
exitwhendmlerr=1

# AdmServer端口和密码
ManagerPassword=qdecoder
ManagerPort=9193

# 序列化线程和队列
assembler.probuf_thread=2
assembler.ringbuf_size=8192

# 主键更新时，不否反查补全所有列的后镜像
assembler.updatepk_select_src=1

# LLT(long lived trasnaction) checkpoint
# 是否开启长事务检查点
check_long_transaction=1
# 每隔多少秒检查一次事务
check_long_transaction_interval=30
# 超过long_transaction_timeout的事务将被写入持久存储，并向前推进位点
long_transaction_timeout=600
# 长事务存储在哪里：kafka|file
long_transaction_storage=file
# 当LLT存储到kafka时：
long_transaction_storage_addr=
long_transaction_storage_topic=defaultapp.long.trans.qdecoder

# 解析位点存储到哪里: zookeeper|file
# 下一次启动后，将从该位点开始解析
next_start_scn.storage=file

# prometheus exposer端口，输出指标，对接prometheus
# http://127.0.0.1:9191/metrics 也可以查看指标
exposer.port=9194
```

## parser.conf中的主要配置

这里以logthread1/parser.conf为例：
```
# 对应RAC节点的THREAD#，logthread1下配置为1，logthread2下配置为2，以次类推
thread_id=1

# 读在线日志和归档日志
extract_mode=online

# 连接assembler的端口
ipinfo.remote_addr=127.0.0.1
ipinfo.remote_port=9192

# 读取日志文件的缓存,单位为KB
parser.max_io_size=1024

# 读取ASM的任务队列
parser.fetch_mq_length=1024

# 读取ASM的线程数
parser.fetch_thread=2

# 发送组件的package队列长度
parser.send_mq_length=8192

# 解析组件的record队列长度
parser.decode_mq_length=8192
```

# QDAdm使用手册

QDecoder提供了一个命令行配置管理工具qdcadm，可以在运行时查看或更新QDecoder的一些配置。如：
```
/app/qdecoder/bin/qdcadm 127.0.0.1:9193 qdecoder list
/app/qdecoder/bin/qdcadm 127.0.0.1:9193 qdecoder get_conf binlog.output.dest
```

查看帮助信息：
```
/app/qdecoder/bin/qdcadm -h
```

用法和参数：
```
/app/qdecoder/bin/qdcadm AdmServer_addr:port AdmServer_pwd command args
例如:
/app/qdecoder/bin/qdcadm 127.0.0.1:9193 qdecoder get_conf check_long_transaction
/app/qdecoder/bin/qdcadm 127.0.0.1:9193 qdecoder set_conf check_long_transaction 0
```

## 获取QDecoder的配置

运行时可以获取QDecoder当前使用的各项配置参考。命令格式为：
```
/app/qdecoder/bin/qdcadm 127.0.0.1:9193 qdecoder get_conf conf_name
```

## 设置QDecoder的配置

一些配置只有在QDecoder启动时读取，如线程数，队列长度，binlog输出等，这些配置在运行时更改无效。

其它配置则可以在运行时更改，如check_long_transaction相关参数，max_lob_size等。

命令格式为：
```
/app/qdecoder/bin/qdcadm 127.0.0.1:9193 qdecoder set_conf conf_name conf_value
```

以下配置参数可以在运行时更改：
* max_lob_size
* assembler.updatepk_select_src
* check_long_transaction
* long_transaction_timeout
* check_long_transaction_interval
* sync_no_pk_table
* ...

# 高可用

暂不支持自动故障恢复和自动故障转移。

当解析位点存储到全局存储如zookeeper时，可以在任意机器上启动QDecoder，接着前面的位点解析。

# 监控告警

QDecoder集成了prometheus exposer，外部可以从QDecoder exposer实时获取各项指标。

## 配置prometheus exposer

assembler.conf:
```
exposer.port=9194
```
然后配置prometheus从QDecoder exposer定时抓取指标值，然后在grafana中展示出来。

也可以直接用浏览器查看指标：
```
http://127.0.0.1:9194/metrics
```

## 主要指标

### 1. redolog解析延迟(单位：秒)

```
# HELP qdecoder_sync_delay sync delay
# TYPE qdecoder_sync_delay gauge
qdecoder_sync_delay{node_name="defaultapp",component_name="parser",parser_id="1",unit="second"} 0.000000
qdecoder_sync_delay{node_name="defaultapp",component_name="parser",parser_id="2",unit="second"} 0.000000
qdecoder_sync_delay{node_name="defaultapp",component_name="CProcManager",proc_manager_id="1",unit="second"} 1.000000
qdecoder_sync_delay{node_name="defaultapp",component_name="CProcManager",proc_manager_id="2",unit="second"} 1.000000
qdecoder_sync_delay{node_name="defaultapp",component_name="CTransManager",unit="second"} 1.000000
```
其中：
* 各parser读取延迟：{component_name=parser, parser_id=1|2|...}
* assembler接收延迟：{component_name=CProcManager, proc_manager_id=1|2|...}
* assembler序列化延迟：{component_name=CTransManager}

### 2. 队列状态

通过队列满百分比来反映组件的性能瓶颈。

```
# HELP qdecoder_queue_full_percent Where is the bottleneck of qdecoder
# TYPE qdecoder_queue_full_percent gauge

qdecoder_queue_full_percent{node_name="defaultapp",component_name="parser",parser_id="1",queue_name="parse_queue"} 0.000000
qdecoder_queue_full_percent{node_name="defaultapp",component_name="parser",parser_id="1",queue_name="send_queue"} 0.000000

qdecoder_queue_full_percent{node_name="defaultapp",component_name="parser",parser_id="2",queue_name="parse_queue"} 0.000000
qdecoder_queue_full_percent{node_name="defaultapp",component_name="parser",parser_id="2",queue_name="send_queue"} 0.000000

qdecoder_queue_full_percent{node_name="defaultapp",component_name="CProcManager",proc_manager_id="1",queue_name="transaction_queue"} 0.000000
qdecoder_queue_full_percent{node_name="defaultapp",component_name="CProcManager",proc_manager_id="2",queue_name="transaction_queue"} 0.000000

qdecoder_queue_full_percent{node_name="defaultapp",component_name="CTransManager",queue_name="serial_queue"} 0.000000
```

* 各parser解析队列：{component_name=parser, parser_id=1|2|..., queue_name=parse_queue}
* 各parser发送队列：{component_name=parser, parser_id=1|2|..., queue_name=send_queue}
* assembler事务队列：{component_name=CProcManager, proc_manager_id=1|2|...， queue_name=transaction_queue}
* assembler序列化队列：{component_name=CTransManager, queue_name=serial_queue}

### 3. 解析流量(单位:MB/s)

```
# HELP qdecoder_workload The workload of each component of qdecoder
# TYPE qdecoder_workload gauge
qdecoder_workload{node_name="defaultapp",component_name="parser",event_type="read_log",parser_id="1",unit="byte"} 0.000000
qdecoder_workload{node_name="defaultapp",component_name="parser",event_type="send_msg",parser_id="1",unit="byte"} 0.000000

qdecoder_workload{node_name="defaultapp",component_name="parser",event_type="read_log",parser_id="2",unit="byte"} 0.000000
qdecoder_workload{node_name="defaultapp",component_name="parser",event_type="send_msg",parser_id="2",unit="byte"} 0.000000

qdecoder_workload{node_name="defaultapp",component_name="CProcManager",event_type="recv_msg",proc_manager_id="1",unit="byte"} 0.000000
qdecoder_workload{node_name="defaultapp",component_name="CProcManager",event_type="recv_msg",proc_manager_id="2",unit="byte"} 0.000000

qdecoder_workload{node_name="defaultapp",component_name="CTransManager",event_type="recv_msg",unit="byte"} 0.000000
qdecoder_workload{node_name="defaultapp",component_name="CTransManager",event_type="write_binlog",unit="byte"} 0.000000
```

* 各parser读取日志量：{component_name=parser, parser_id=1|2|..., event_type=read_log}
* 各parser解析日志量：{component_name=CTransManager, event_type=recv_msg}
* assembler序列化binlog量：{component_name=CTransManager, event_type=write_binlog}

### 4. 解析事务总数

```
# HELP qdecoder_transactions_number_total How many transactions have been handled ?
# TYPE qdecoder_transactions_number_total gauge
qdecoder_transactions_number_total{node_name="defaultapp",component_name="CProcManager",proc_manager_id="2",when_count="commit"} 0.000000
qdecoder_transactions_number_total{node_name="defaultapp",component_name="CProcManager",proc_manager_id="1",when_count="commit"} 0.000000

qdecoder_transactions_number_total{node_name="defaultapp",component_name="CTransManager",when_count="commit"} 0.000000
qdecoder_transactions_number_total{node_name="defaultapp",component_name="CTransManager",when_count="binlog"} 0.000000
```

* 各parser分发的事务数:{component_name=CProcManager, proc_manager_id=1|2|...}
* assembler序列化的事务数:{component_name=CTransManager}

注意：可以由grafana计算TPS.

### 5. 解析数据行总数

```
# HELP qdecoder_rows_number_total How many rows has been handled ?
# TYPE qdecoder_rows_number_total gauge
qdecoder_rows_number_total{node_name="defaultapp",component_name="CProcManager",proc_manager_id="1"} 0.000000
qdecoder_rows_number_total{node_name="defaultapp",component_name="CProcManager",proc_manager_id="2"} 0.000000

qdecoder_rows_number_total{node_name="defaultapp",component_name="CTransManager",operation="all"} 0.000000
qdecoder_rows_number_total{node_name="defaultapp",component_name="CTransManager",operation="delete"} 0.000000
qdecoder_rows_number_total{node_name="defaultapp",component_name="CTransManager",operation="update"} 0.000000
qdecoder_rows_number_total{node_name="defaultapp",component_name="CTransManager",operation="insert"} 0.000000
```

* 总行数：{component_name=CTransManager， operation＝all}
* insert行数：{component_name=CTransManager， operation＝insert}
* update行数：{component_name=CTransManager， operation＝update}
* delete行数：{component_name=CTransManager， operation＝delete}

### 6. 内存开销(单位: MB)

```
# HELP qdecoder_memory_used_total How much memory used ?
# TYPE qdecoder_memory_used_total gauge
qdecoder_memory_used_total{node_name="defaultapp",component_name="parser",parser_id="1",unit="MB"} 0.000000
qdecoder_memory_used_total{node_name="defaultapp",component_name="parser",parser_id="2",unit="MB"} 0.000000
qdecoder_memory_used_total{node_name="defaultapp",component_name="assembler",unit="MB"} 0.000000
```

* 各parser内存用量: {component_name=parser, parser_id=1|2|...}
* assembler内存用量: {component_name=assembler}

### 7. parser状态

各parser是否已连接到assembler, 1表示在线，0表示不在线。

```
# HELP qdecoder_parser_status Is the parser OK ? 1:online, 0:offline
# TYPE qdecoder_parser_status gauge
qdecoder_parser_status{node_name="defaultapp",parser_id="2"} 0.000000
qdecoder_parser_status{node_name="defaultapp",parser_id="1"} 0.000000
```

# 故障诊断

## 查看log

### assembler的log
```
/app/qdecoder/defaultapp/assembler/assembler.log
```

### 各arser的log
```
/app/qdecoder/defaultapp/parser/loghreadN/parser.log
```

## 查看统计信息

### assembler的统计信息
```
/app/qdecoder/defaultapp/assembler/assembler.stat
```

### parser的统计信息
```
/app/qdecoder/defaultapp/parser/logthreadN/parser.stat
```

# 版本发布历史

### QDecoder 3.0, 2022/01/08
### QDecoder 2.3, 2021/11/01
### QDecoder 2.2, 2021/07/29
### QDecoder 2.1, 2021/04/13
### QDecoder 2.0, 2020/09/30
### QDecoder 1.0, 2019/12/12
