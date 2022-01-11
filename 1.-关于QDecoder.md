
## QDecoder简介

QDecoder是一款oracle日志解析软件，能够从oracle数据库读取在线日志文件和归档日志文件，解析出DDL和DML操作，输出binlog到kafka或者socket。

QDecoder支持按表过滤数据，只输出用户指定的表上的操作。

QDecoder支持多种输出目的地，可以把binlog输出到kafka, file或socket。用户根据需要，选取一种方式获取binlog。

QDecoder输出的binlog以ProtoBuf打包，和canal输出的binlog格式兼容，消费者可以轻松解包使用。

QDecoder由两大组件组成：
* **parser**: 读取oracle redo 日志，解析出DML和DDL操作，将解析结果交给assembler。
    - 一个parser解析一个oracle RAC节点的redo日志，RAC的多个节点，需要启动多个parser。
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


## Release Note

* 解析日志文件的性能提升到200MB/s。
* parser无状态运行。
* 支持在本地文件或kafka存储和恢复LLT(long lived transaction)，以向前推进解析位点。
* 支持在本地文件或zookeeper存储解析位点。
* 支持binlog输出到kafka和socket。
* 支持从本地文件或zookeeper加载配置信息。