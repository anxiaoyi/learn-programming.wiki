## 体系结构

- **查看进程**: `ps -ef | grep mysqld`
- **配置文件查找顺序**: `mysql --help | grep my.cnf`
- **查看数据库所在路径**: `mysql> SHOW VARIABLES LIKE 'datadir';`
- **查看支持的存储引擎**: `mysql> SHOW ENGINES;`
- **使用 TCP/IP 套接字连接**: `mysql -h192.168.0.101 -udavid -p`, 通过 TCP/IP 连接的 MySQL 实例，MySQL 数据库会先检查一张权限视图，用来判断 IP 是否允许连接: 

```bash
mysql> USE mysql;
mysql> SELECT host,user FROM user;
```

- **使用命名管道连接**: `-enable-named-pipe`
- **使用共享内存连接**: `--shared-memory --protocol=memory`
- **使用 UNIX 域套接字连接**: 

```bash
mysql> SHOW VARIABLES LIKE 'socket';
mysql -uroot -S /var/run/mysqld/mysqld.sock -p
```

![MySQL 体系结构](https://www.mysql.com/common/images/PSEA_diagram.jpg)

- MySQL 是单进程多线程架构
- 注意: 存储引擎是基于表的，而不是数据库
- 从 5.5.8 开始，**InnoDB** 存储引擎是默认的存储引擎

## InnoDB

- **查看版本**: `mysql> SHOW VARIABLES LIKE 'innodb_version'`
- **查看读/写线程数量**: `mysql> SHOW VARIABLES LIKE 'innodb_%io_threads';`
- **观察 INNODB 过去若干秒的状态**: `mysql> SHOW ENGINE INNODB STATUS;`
- **查看 purge 线程数量**: `mysql> SHOW VARIABLES LIKE 'innodb_purge_threads';`
- **查看 MySQL 版本**: `mysql> SELECT VERSION();`
- **显示内存缓冲池的大小，极大影响数据库性能**: `mysql> SHOW VARIABLES LIKE 'innodb_buffer_pool_size';`
- **显示缓冲区数量**: `mysql> SHOW VARIABLES LIKE 'innodb_buffer_pool_instances';`
- **显示缓冲区热点数据非热点数据比例**: `mysql> SHOW VARIABLES LIKE 'innodb_old_blocks_pct';`
- **缓冲区中默认页大小**: 16 KB
- **缓冲区默认淘汰算法**: LRU
- **观察缓冲池的运行状态**: `mysql> SELECT POOL_ID, HIT_RATE, PAGES_MADE_YOUNG, PAGES_NOT_MADE_YOUNG FROM information_schema.INNODB_BUFFER_POOL_STATS;`

```
←      new      37%    old       →
                  ↓
------------------------------------
|   热点数据       |  非热点数据    |
------------------------------------
```

观察 **InnoDB** 状态:

```
----------------------
BUFFER POOL AND MEMORY
----------------------
Buffer pool hit rate 881 / 1000, young-making rate 120 / 1000 not 0 / 1000
```
