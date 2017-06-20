## Maven pom.xml 大体结构

```xml
<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
  xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">

  <properties></properties>

  <dependencies>
    <dependency></dependency>
  </dependencies>

  <build>
    <plugins>
      <plugin>
      </plugin>
    </plugins>
  </build>
  
</project>
```

---

执行

```bash
mvn compile
```

意味着:

- It's a **phase** which execute the compiler **plugin** with compile **goal**
- Compiler plugin got different goals. For mvn compile it's mapped to a specific goal, the compile goal.
- It's the same as running `mvn compiler:compile`

---

**Each Build Lifecycle is Made Up of Phases**:

```bash
mvn <phase> { Ex: mvn install }
```

**A Build Phase is Made Up of Plugin Goals**:

**Most of Maven's functionality is in plugins**. A plugin provides a set of goals that can be executed using the following syntax:

```bash
mvn [plugin-name]:[goal-name]
```

## 创建工程

```bash
mvn archetype:generate -DgroupId=com.mycompany.app -DartifactId=my-app -DarchetypeArtifactId=maven-archetype-quickstart -DinteractiveMode=false
```

## 依赖

```xml
<dependency>
  <groupId>junit</groupId>
  <artifactId>junit</artifactId>
  <version>4.11</version>
  <!-- The type of dependency, default is jar -->
  <type>jar</type>
  <!-- config the relationship between classpath and dependency -->
  <scope>test</scope>
  <optional></optional>
  <exclusions></exclusions>
</dependency>
```

---

**scope**: 依赖范围用来控制依赖与三种 classpath (编译 classpath、测试 classpath、运行 classpath) 的关系。

Maven 有以下几种依赖范围:

- **compile**: 编译依赖范围 (默认)，对于编译、测试、运行三种 classpath 都有效，如 `spring-core`
- **test**: 测试依赖范围，只对于测试 classpath 有效，如 `JUnit`
- **provided**: 对于编译、测试有效，如 `servlet-api`，因为运行的时候，容器已经提供，所以不需要 Maven 重复引入一遍
- **runtime**: 运行时依赖范围，对于测试、运行有效，如 `JDBC 驱动实现`，编译的时候只需要 **JDBC** 提供的接口就可以
- **system**: 依赖范围同 **provided**，需通过 `systemPath` 显示指定依赖文件的路径

---

**依赖调解 (Dependency Mediation)**:

- **第一规则: 路径最近者优先**
- **第二规则: 第一声明者优先**

---

**排除依赖**:

**替换掉某个传递性依赖** 应该怎么办:

```xml
<dependencies>
  <dependency>
    <groupId>sample.ProjectB</groupId>
    <artifactId>Project-B</artifactId>
    <version>1.0-SNAPSHOT</version>
    <exclusions>
      <exclusion>
        <!-- Exclude Project-E from Project-B -->
        <groupId>sample.ProjectE</groupId> 
        <artifactId>Project-E</artifactId>
      </exclusion>
    </exclusions>
  </dependency>
  <!-- declare another one -->
  <dependency>
    <groupId>sample.ProjectE</groupId>
    <artifactId>Project-E</artifactId>
    <version>1.0</version>
  </dependency>
</dependencies>
```

## 属性

```xml
<properties>
  <redis-hosts>localhost:6379,localhost:6380,localhost:6381,localhost:6382,localhost:6383,localhost:6384,localhost:6385</redis-hosts>
  <sentinel-hosts>localhost:26379,localhost:26380,localhost:26381</sentinel-hosts>
  <cluster-hosts>localhost:7379,localhost:7380,localhost:7381,localhost:7382,localhost:7383,localhost:7384,localhost:7385</cluster-hosts>
</properties>
```

代码中引用:

```java
String envRedisHosts = System.getProperty("redis-hosts");
String envSentinelHosts = System.getProperty("sentinel-hosts");
String envClusterHosts = System.getProperty("cluster-hosts");
```

## 插件

### Maven 编译器插件

The Compiler Plugin is used to compile the sources of your project. Since 3.0, the default compiler is `javax.tools.JavaCompiler` (if you are using java 1.6) and is used to compile Java sources.

```xml
<!-- https://mvnrepository.com/artifact/org.apache.maven.plugins/maven-compiler-plugin -->
<plugin>
  <groupId>org.apache.maven.plugins</groupId>
  <artifactId>maven-compiler-plugin</artifactId>
  <version>3.6.1</version>
  <configuration>
    <verbose>true</verbose>
    <fork>true</fork>
    <!-- Set initial memory size to 128M -->
    <meminitial>128m</meminitial>
    <!-- Set Maximum memory usage to 512M -->
    <maxmem>512m</maxmem>
    <compilerArgs>
      <arg>-verbose</arg>
      <arg>-Xlint:all,-options,-path</arg>
    </compilerArgs>
    <configuration>
      <!-- Using Java 8 language features -->
      <source>1.8</source>
      <!-- Compile by using JVM 1.8 -->
      <target>1.8</target>
    </configuration>
  </configuration>
</plugin>
```

具体介绍请参考 [Apache Maven Compiler Plugin](https://maven.apache.org/plugins/maven-compiler-plugin/)

### Source 插件

创建一个 Jar 文件，默认放在 `target` 目录下

```xml
<!-- https://mvnrepository.com/artifact/org.apache.maven.plugins/maven-compiler-plugin -->
<plugin>
  <groupId>org.apache.maven.plugins</groupId>
  <artifactId>maven-source-plugin</artifactId>
  <version>3.0.1</version>
  <configuration>
    <outputDirectory>/absolute/path/to/the/output/directory</outputDirectory>
    <finalName>filename-of-generated-jar-file</finalName>
    <!-- Whether the java sources will be attached to the artifact list of the project -->
    <attach>false</attach>
    <executions>
      <!-- Configure a execution task -->
      <execution>
        <!-- id of task -->
        <id>attach-sources</id>
        <!-- specify which goals want to execute -->
        <goals>
          <goal>jar</goal>
        </goals>
      </execution>
    </executions>
  </configuration>
</plugin>
```

具体介绍请参考 [Apache Maven Source Plugin](https://maven.apache.org/plugins/maven-source-plugin/)

## 参考

- [What are Maven goals and phases and what is their difference?](https://stackoverflow.com/questions/16205778/what-are-maven-goals-and-phases-and-what-is-their-difference)
- [《Maven 实战》]
