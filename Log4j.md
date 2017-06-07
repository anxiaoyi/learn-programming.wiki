## 1 配置

- **配置文件**: `log4j.properties` 或 `log4j.xml` 放在 `classpath` 中，也可以选择不同的文件名字: `-Dlog4j.configuration="file_name"`

```
log4j.rootLogger = DEBUG, testAppender
log4j.logger.dataAccessLogger = com.apress.logging.logger
log4j.appender.testAppender=org.apache.log4j.ConsoleAppender
log4j.appender.testAppender.layout=org.apache.log4j.PatternLayout
log4j.appender.testAppender.layout.conversionPattern=%m%n
```

- **%m**: 代表消息
- **%n**: 代表回车符

```
# define the root logger with two appenders writing to console and file
log4j.rootLogger = DEBUG, CONSOLE, FILE

#define your own logger named com.foo
#and assign level and appender to your own logger
log4j.logger.com.foo=DEBUG,FILE

#define the appender named FILE
log4j.appender.FILE=org.apache.log4j.FileAppender
log4j.appender.FILE.File=${user.home}/log.out

#define the appender named CONSOLE
log4j.appender.CONSOLE=org.apache.log4j.ConsoleAppender
log4j.appender.CONSOLE.conversionPattern=%m%n
```

- **{user.home}**: 优先从 **system properties** 中搜索 Key

有几个组件如 **Filter, AsyncAppender, ObjectRenderer** 等只能通过 **XML** 进行配置:

```xml
<?xml version="1.0" encoding="UTF-8" ?>
<!DOCTYPE log4j:configuration SYSTEM "log4j.dtd">
<log4j:configuration>
  <appender name="dataAccessLogger" class="org.apache.log4j.ConsoleAppender">
    <layout class="org.apache.log4j.PatternLayout">
      <param name="conversionPattern" value="%m%n"/>
    </layout>
  </appender>
  <logger name="com.apress.logging.log4j" additivity="false">
    <level value="debug"/>
    <appender-ref ref="dataAccessLogger"/>
  </logger>
  <root>
    <priority value ="debug" />
    <appender-ref ref="dataAccessLogger"/>
  </root>
</log4j:configuration>
```

### 初始化过程

[`LogManager`](https://github.com/apache/log4j/blob/BRANCH_1_3_ABANDONED/src/main/java/org/apache/log4j/LogManager.java)

### VM 选项

- **log4j.configuration**: 配置文件
- **log4j.configurationClass**: 自己定义的用来取代 `log4j.configurationClass` 的初始化文件
- **log4j.debug**: 开启 `log4j` 内部的日志信息

```bash
java -Dlog4j.configuration=config_file yourapp
```

### 创建一个 Log4j 配置文件

```
log4j.rootLogger = DEBUG, testAppender
log4j.logger.com.apress.logging.log4j=DEBUG,testAppender
log4j.appender.testAppender.layout.conversionPattern=%p-%m%n
```

- **log4j.logger.com.apress.logging.log4j**: 定义了一个命名为 **com.apress.logging.log4j** 的 logger
- **%p**: 打印消息的 Level

```java
Logger.logger = Logger.getLogger("com.apress.logging.log4j");
logger.info("Hello this is an info message");
```

运行之后，会发现消息打印了两次，因为这条消息同时冒泡给了 **com.apress.logging.log4j** 和 **rootLogger**，两个 **loggers** 都打印了，我们可以关闭其中一个 logger:

```
log4j.additivity.com.apress.logging.log4j=false
```

### 动态加载配置

```
PropertyConfigurator.configureAndWatch(String configFilename, long delay)
```

### 多种语言

```
log4j.logger.loggerName.resourceBundle=resourceBundle_name
```

## 2 Appender - 日志的目的地

|属性|描述|
|---||---|
|layout|怎样格式化消息|
|target|输出到哪里|
|level|level|
|threshold|最低输出门限|
|filter|过滤器|

```
log4j.logger.[logger-name] = level, appender1, apender2, ... appendern
```

```xml
<logger name="com.apress.logging.log4j" additivity="false">
  <appender-ref ref="appender1"/>
  <appender-ref ref="appender2"/>
</logger>
```

**`log4j` 是线程安全的**

### ConsoleAppender

```
log4j.rootCategory=debug,console
log4j.logger.com.apress.logging.log4j=debug,console
log4j.additivity.com.apress.logging.log4j=false

log4j.appender.console=org.apache.log4j.ConsoleAppender
#try assigning the destination to be error stream
log4j.appender.console.target=System.err

#set a layout for the console appender and set the conversion pattern
log4j.appender.console.layout=org.apache.log4j.PatternLayout
log4j.appender.console.layout.conversionPattern=%m%n
```

### FileAppender

```
log4j.logger.com.apress.logging.log4j=debug,dest
log4j.additivity.com.apress.logging.log4j=false

log4j.appender.dest = org.apache.log4j.FileAppender
#set the name of the file
log4j.appender.dest.File=${user.home}/log.out

#setting the immediate flush to true (default)
log4j.appender.dest.ImmediateFlush=true

#setting the threshold
log4j.appender.dest.Threshold=debug

#setting the append to false, overwrite
log4j.appender.dest.Append=false

#set a layout for the appender
log4j.appender.dest.layout=org.apache.log4j.PatternLayout
log4j.appender.dest.layout.conversionPattern=%m%n
```

## 参考

- [《Pro Apache Log4j, Second Edition》]
