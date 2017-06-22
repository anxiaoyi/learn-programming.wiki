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

**Maven** 预定义的属性:

|属性|说明|
|---|---|
|`${basedir}`|项目根目录|
|`${version}`|表示项目版本|
|`${project.artifactId}`|对应 `<artifactId>` 节点的值|
|`${project.build.sourceDirectory}`|项目的主源码目录，默认 `src/main/java/`|
|`${project.build.testSourceDirectory}`|项目的测试源码目录，默认 `src/test/java/`|
|`${project.build.directory}`|项目的构建输出目录，默认 `target/`|
|`${project.outputDirectory}`|项目主代码编译输出目录，默认 `target/classes`|
|`${project.testOutputDirectory}`|项目测试代码编译输出目录，默认 `target/testclasses`|
|`${project.groupId}`|项目的 `groupId`|
|`${project.build.finalName}`|项目打包输出文件名称，默认 `${project.artifactId}` - `${project.version}`|

更多:

- [Maven Properties Guide](https://cwiki.apache.org/confluence/display/MAVEN/Maven+Properties+Guide)
- [List of predefined Maven properties](https://github.com/cko/predefined_maven_properties/blob/master/README.md)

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

### Maven Surefire 插件

用来在 `test` 阶段执行单元测试，它是一个测试运行器 (Test Runner)，它能很好的兼容 JUnit 3，JUnit 4，TestNG，默认情况下将会在

```
${basedir}/target/surefire-reports/TEST-*.xml
```

产生测试报告。默认情况下，`test` 目标将会自动执行测试源码路径下所有符合一组命名模式的测试类。这组模式为:

- `**/Test*.java`: 任何子目录下所有命名为 Test 开头的 Java 类
- `**/*Test.java`: 任何子目录下所有命名为以 Test 结尾的 Java 类
- `**/*TestCase.java`: 任何子目录下所有命名为 TestCase 结尾的 Java 类

---

**跳过测试**:

```bash
mvn package -DskipTests
```

**跳过测试代码的编译**:

```bash
mvn package -Dmaven.test.skip=true
```

---

如何运行:

```bash
mvn surefire:test
```

```xml
<project>
  [...]
  <build>
    <pluginManagement>
      <plugins>
        <plugin>
          <groupId>org.apache.maven.plugins</groupId>
          <artifactId>maven-surefire-plugin</artifactId>
          <version>2.20</version>
          <configuration>
            <!-- true: we use a manifest-only JAR -->
            <!-- false: we use an isolated class loader -->
            <useSystemClassLoader>true</useSystemClassLoader>
            <!-- to skip running the tests -->
            <skipTests>true</skipTests>
            <!-- choosing the right forking strategy and
                 parallel execution settings can have
                 substantial impact on the memory requirements
                 and the execution time of your build system -->
            <forkMode>once</forkMode>
            <systemProperties>
			  <property>
				<name>transporter</name>
				<value>${transporter}</value>
			  </property>
			  <property>
				<name>serialization</name>
				<value>${serialization}</value>
			  </property>
          </configuration>
        </plugin>
      </plugins>
    </pluginManagement>
  </build>
  [...]
</project>
```

具体介绍请参考 [Apache Maven Surefire Plugin](http://maven.apache.org/surefire/maven-surefire-plugin/)

## 聚合

一条命令构建两个模块。外部 `pom.xml` 文件定义如下:

```xml
<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
	     xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/maven-v4_0_0.xsd">
  <packaging>pom</packaging>
  <modules>
    <module>dubbo-common</module>
    <module>dubbo-rpc</module>
  </modules>
</project>
```

- **module**: 填写的是目录名

## 继承

子模块通过声明 `parent` 来继承 `pom.xml` 文件

```xml
<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
	     xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/maven-v4_0_0.xsd">
  <parent>
	<groupId>com.alibaba</groupId>
	<artifactId>dubbo-parent</artifactId>
	<version>2.5.4-SNAPSHOT</version>
  </parent>
  <artifactId>dubbo-rpc</artifactId>
  <packaging>pom</packaging>
  <name>${project.artifactId}</name>
  <description>The rpc module of dubbo project</description>
  <modules>
	<module>dubbo-rpc-api</module>
	<module>dubbo-rpc-default</module>
  </modules>
</project>
```

可继承的 POM 元素:

- groupId
- version
- description
- organization
- inceptionYear
- url
- developers
- contributors
- distributionManagement
- issueManagement
- ciManagement
- scm
- mailingLists
- properties
- dependencies
- dependencyManagement
- repositories
- build
- reporting

直接使用 `dependencies` 元素在父 `pom.xml` 声明所有依赖，然后子 `pom.xml` 再继承，这样会出现问题，因为子 `pom.xml` 有可能不需要父 `pom.xml` 声明的所有依赖。这个问题可以使用 `dependencyManagement` 来解决。

声明在 `dependencyManagement` 下的依赖声明不会引入实际的依赖，但是能够约束 `dependencies` 下的依赖使用。

```xml
<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
	     xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/maven-v4_0_0.xsd">
  <dependencyManagement>
    <dependencies>
	  <dependency>
	    <groupId>org.springframework</groupId>
	    <artifactId>spring-framework-bom</artifactId>
	    <version>${spring_version}</version>
	    <type>pom</type>
	    <scope>import</scope>
	  </dependency>
	  <dependency>
	    <groupId>org.easymock</groupId>
	    <artifactId>easymock</artifactId>
	    <version>${easymock_version}</version>
	    <scope>test</scope>
	  </dependency>
      <dependency>
		<groupId>commons-logging</groupId>
		<artifactId>commons-logging-api</artifactId>
		<version>${jcl_version}</version>
	  </dependency>
    </dependencies>
  </dependencyManagement>
  
  <dependencies>
    <dependency>
	  <groupId>org.easymock</groupId>
	  <artifactId>easymock</artifactId>
    </dependency>
  </dependencies>
</project>
```

子模块的 `pom.xml` 只需要声明 `dependencies` 就可以了:

```xml
<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
	     xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/maven-v4_0_0.xsd">
  <dependencies>
	<dependency>
	  <groupId>commons-logging</groupId>
	  <artifactId>commons-logging-api</artifactId>
	  <scope>provided</scope>
	</dependency>
  </dependencies>
</project>
```

## Maven Profile

```xml
<profiles>
  <profile>
	<id>test</id>
    <!-- activate test profile when .project file missing -->
	<activation>
	  <file>
		<missing>.project</missing>
	  </file>
	</activation>
	<modules>
	  <module>dubbo-test</module>
	</modules>
  </profile>
  <profile>
	<id>hudson</id>
	<build>
	  <plugins>
		<plugin>
		  <groupId>org.apache.maven.plugins</groupId>
		  <artifactId>maven-surefire-plugin</artifactId>
		  <configuration>
			<testFailureIgnore>true</testFailureIgnore>
		  </configuration>
		</plugin>
	  </plugins>
	</build>
  </profile>
</profiles>
```

激活 `test` 编译环境:

```bash
mvn clean install -Ptest
```

激活 `hudson` 编译环境:

```bash
mvn clean install -Phudson
```

## 参考

- [What are Maven goals and phases and what is their difference?](https://stackoverflow.com/questions/16205778/what-are-maven-goals-and-phases-and-what-is-their-difference)
- [《Maven 实战》]
