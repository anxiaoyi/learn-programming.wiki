## Maven pom.xml 大体结构

```xml
<project>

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
  </configuration>
</plugin>
```

具体介绍请参考 [Apache Maven Source Plugin](https://maven.apache.org/plugins/maven-source-plugin/)

## 参考

- [What are Maven goals and phases and what is their difference?](https://stackoverflow.com/questions/16205778/what-are-maven-goals-and-phases-and-what-is-their-difference)
