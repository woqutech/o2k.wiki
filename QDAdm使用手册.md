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

