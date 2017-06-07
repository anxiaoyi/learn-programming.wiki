## 1 体系结构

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

## 2 InnoDB

### 2.1 缓冲区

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

### 2.2 重做日志缓存

InnoDB 存储引擎的内存区域除了有缓冲池外，还有重做日志缓冲 (redo log buffer)。InnoDB 存储引擎首先将重做日志信息先放入到这个缓冲区，然后按一定频率将其刷新到重做日志文件。因为一般情况下每一秒钟会将重做日志缓冲刷新到日志文件，因此重做日志缓存一般不需要设置很大:

```
mysql> SHOW VARIABLES LIKE 'innodb_log_buffer_size';
```

下面三种情况都会刷新重做日志缓存:

- Master Thread 每一秒
- 每个事务提交时
- 当重做日志缓冲池剩余空间小于 1/2 时

### 2.3 Checkpoint 技术

缓冲池的设计目的是为了协调 CPU 速度与磁盘速度的红狗，因此页的操作首先都是在缓冲池中完成的。**为了避免发生数据丢失的问题，当前事务数据库系统普遍采用了 Write Ahead Log 策略，即当事务提交时，先写重做日志，再修改页**。这也是 ACID 中 D (Durability) 的要求。

完全可以通过重做日志来恢复整个数据库系统中的数据到宕机发生的时刻的可能性，取决于:

- 缓冲池可以缓存数据库中所有的数据
- 重做日志可以无限增大

然而上述两个条件都难以保证。由此 Checkpoint 技术的目的就是解决以下几个问题:

- 缩短数据库恢复时间
- 缓冲池不够用时，将脏页刷新到磁盘
- 重做日志不可用时，刷新脏页

当宕机的时候，只需要对 Checkpoint 后的重做日志进行恢复，这样就大大缩短了恢复时间. 对于 InnoDB 存储引擎，其是通过 LSN (Log Sequence Number) 来标记版本的。每个页有 LSN，重做日志中也有 LSN，Checkpoint 也有 LSN:

```
---
LOG
---
Log sequence number 2840251
Log flushed up to   2840251
Pages flushed up to 2840251
Last checkpoint at  2840242
```

Checkpoint 所做的事情无外乎是将缓冲池中的脏页刷回到磁盘。不同之处在于每次刷新多少页到磁盘，每次从哪里取脏页，以及什么时间触发 Checkpoint。在 InnoDB 存储引擎内部，有两种 Checkpoint，分别为:

- **Sharp Checkpoint**: 数据库关闭时把**所有的脏页**都刷新回磁盘，这是默认的工作方式
- **Fuzzy Checkpoint**: 数据库运行时采用的工作方式，刷新一部分脏页

### 2.4 Master Thread 的工作方式

InnoDB 存储引擎的主要工作都是在一个单独的后台线程 Master Thread 中完成的

## 参考

- [《MySQL 技术内幕 - InnoDB 存储引擎》]
