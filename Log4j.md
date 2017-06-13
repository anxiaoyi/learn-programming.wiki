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
|---|---|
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

### RollingFileAppender

|属性|描述|
|---|---|
|maxFileSize|默认 10MB|
|maxBackupIndex|默认 1|

```
log4j.logger.com.apress.logging.log4j=debug,dest
log4j.additivity.com.apress.logging.log4j=false

#define the appender
log4j.appender.dest = org.apache.log4j.RollingFileAppender

#set the name of the file
log4j.appender.dest.File=${user.home}/log.out

#setting the immediate flush to true (default)
log4j.appender.dest.ImmediateFlush=true

#setting the threshold
log4j.appender.dest.Threshold=ERROR

#setting the append to true, don’t overwrite
log4j.appender.dest.Append=true

#set the maximum file size before rollover
log4j.appender.dest.MaxFileSize=10KB

#set the backup index
log4j.appender.dest.MaxBackupIndex=2
```

### DailyRollingFileAppender

```
log4j.logger.com.apress.logging.log4j=debug,dest
log4j.additivity.com.apress.logging.log4j=false

#define the appender
log4j.appender.dest = org.apache.log4j.DailyRollingFileAppender

#set the name of the file
log4j.appender.dest.File=${user.home}/log.out

#setting the immediate flush to true (default)
log4j.appender.dest.ImmediateFlush=true

#setting the threshold
log4j.appender.dest.Threshold=ERROR

#setting the append to false, overwrite
log4j.appender.dest.Append=true

#set the DatePattern
log4j.appender.dest.DatePattern='.' yyyy-MM-dd
```

|DatePattern|说明|
|---|---|
|'.' yyyy-MM|月底 roll over|
|'.' yyyy-MM-dd|每天24点|
|'.' yyyy-MM-dd-a|`log.out-2002-09-30-AM` 以及 `log.out-2002-09-30-PM`|
|'.' yyyy-MM-dd-HH|`log.out.2002-09-30-09`|
|'.' yyyy-MM-dd-HH-mm|每分钟|
|'.' yyyy-ww|按照每周|

### AsyncAppender

无法通过 `properties` 文件配置

### JDBCAppender

```
#configuring the custom logger
log4j.logger.com.apress.logging.log4j=DEBUG,DB

log4j.appender.DB=org.apache.log4j.jdbc.JDBCAppender
log4j.appender.DB.URL=jdbc:odbc:dbdef
log4j.appender.DB.user=system
log4j.appender.DB.password=manager
log4j.appender.DB.sql=INSERT INTO LOGGING_DATA VALUES('%x','%d{yyyy-MM-
dd}','%C','%p','%m')
```

## 3 格式化日志

![](assets/Log4j/17-06-13-19:50:55_1090_769.png)

### 3.1 SimpleLayout - 保持简单就好

- 只输出 `INFO` 级别的消息，忽略其它消息
- 不会处理 `java.lang.Throwable`

```
INFO - "A Message"
```

### 3.2 Thread-Time-Category-Context—TTCCLayout

包含如下信息:

- 线程
- 时间
- 类别
- 上下文: NDC 信息
- 忽略 `java.lang.Throwable`

`ttcc.properties` 文件的内容如下所示:

```
#configuring the root logger
log4j.rootLogger=DEBUG,CONSOLE

#configuring the named logger
log4j.logger.com.apress.logging.log4j=DEBUG, CONSOLE

#configuring the appender CONSOLE
log4j.appender.CONSOLE=org.apache.log4j.ConsoleAppender
log4j.appender.CONSOLE.layout=org.apache.log4j.TTCCLayout

#configuring the layout TTCCLayout
log4j.appender.CONSOLE.layout.ThreadPrinting=false
log4j.appender.CONSOLE.layout.ContextPrinting=false
log4j.appender.CONSOLE.layout.CategoryPrefixing=false
log4j.appender.CONSOLE.layout.DateFormat=RELATIVE
```

输出如下所示:

```
40 INFO 22.0 - The sqrt value: 4.69041575982343
50 INFO 44.0 - The sqrt value: 6.6332495807108
```

### 3.2 DateLayout

|Date Format| Meaning|
|---|---|
|NULL| No date or time is displayed.|
|RELATIVE| Displays the time elapsed after the application was started.|
|DATE| Formats the date with the dd MMM YYYY HH:mm:ss,SSS pattern—for example, 10 Oct 2002 15:30:39,450. The final SSS represents the time elapsed after the application was started.|
|ABSOLUTE| Formats a date with the HH:mm:ss,SSS pattern—for example, 10:49:33, 459.|
|ISO8601| Formats a date with the yyyy-MM-dd HH:mm:ss,SSS pattern—for example, 2002-10-20 10:49:33,459.|

### 3.3 HTMLLayout

```
#configuring the custom logger
log4j.logger.com.apress.logging.log4j=DEBUG,FILE

log4j.appender.FILE=org.apache.log4j.FileAppender

log4j.appender.FILE.File=htmlLayout.html
log4j.appender.FILE.layout=org.apache.log4j.HTMLLayout
log4j.appender.FILE.layout.Title=HTML Layout Demo
log4j.appender.FILE.layout.LocationInfo=true
```

### 3.4 XMLLayout

`xml.properties` 文件的内容如下所示:

```
#configuring the custom logger
log4j.logger.com.apress.logging.log4j=DEBUG,FILE

log4j.appender.FILE=org.apache.log4j.FileAppender

log4j.appender.FILE.File=xmlLayout.xml
log4j.appender.FILE.layout=org.apache.log4j.xml.XMLLayout
log4j.appender.FILE.layout.LocationInfo=true
```

### 3.5 PatternLayout

|Bean| Property| Method| Description Default|
|---|---|---|---|
|conversionPattern| setConversionPattern()| Sets the conversion pattern| %r [%t] %p %c %x - %m%n|

- **c**: The `Logger` used to invoke this logging request.
- **C**: The fully qualified name of the `Logger` invoking this logging request.
- **d**: The date of the logging request.
- **F**: 调用打印日志的代码所在的文件
- **l**: The location information.
- **L**: 行号
- **m**: 消息
- **M**: 方法
- **n**: 行分隔符
- **p**: Level
- **r**: 相对毫秒
- **t**: 线程
- **x**: NDC 信息
- **X**: MDC 信息
- **%**: 字面量

```
#configuring the custom logger
log4j.logger.com.apress.logging.log4j=DEBUG,CONSOLE

log4j.appender.CONSOLE=org.apache.log4j.ConsoleAppender

log4j.appender.CONSOLE.layout=org.apache.log4j.PatternLayout
log4j.appender.CONSOLE.layout.ConversionPattern=%d{yyyy-MM-dd}-%t-%x-%-5p-%-
10c:%m%n
```

输出如下:

```
2002-10-20-main-22.0-INFO -com.apress.logging.log4j:The sqrt value:
4.69041575982343
2002-10-20-main-44.0-INFO -com.apress.logging.log4j:The sqrt value:
6.6332495807108
```

## 4. 最佳实践

- 为 `Logger` 使用 **package-based naming convention** 对象
- 关闭父 `Logger`: 

```
log4j.logger.[logger name].additivity=false
```

- 在打印日志之前，检查 `Logging` 是否开启

```java
if (logger.isDebugEnabled()) {
    ...
}
```

## 参考

- [《Pro Apache Log4j, Second Edition》]
