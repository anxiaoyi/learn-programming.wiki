## ANT

**ANT**: Another Neat Tool
**版本**: `ant -version`

写 `Tomcat` 这位作者 James Duncan Davidson，写的 `Ant`

## 编译文件

一般来说 `ant` 的编译文件命名为 `build.xml`，并放在根目录下，但其实也没有特别严格的要求。

```xml
<?xml version="1.0"?>
<project name="Hello World Project" default="info">
<target name="info">
  <echo>Hello World - Welcome to Apache Ant!</echo>
</target>
</project>
```

`ant` 需要一个 `project` 元素和至少一个 `target` 元素. `target` 可以配置如下属性:

|属性|描述|
|---|---|
|name|项目的名字(可选)|
|default|这个项目默认的 `target`|
|basedir|根目录(可选)|

---

`target` 之间可以互相依赖:

```xml
<target name="deploy" depends="package">
  ....
</target>
<target name="package" depends="clean,compile">
  ....
</target>
<target name="clean" >
  ....
</target>
<target name="compile" >
  ....
</target>
```

`target` 可配置的属性如下:

|属性|描述|
|---|---|
|name|`target` 的名字(必须)|
|depends|以逗号分割的依赖项|
|description|`target` 的简短描述(可选)|
|if|满足 `if` 逻辑表达式才执行(可选)|
|unless|把 `target` 添加到指定扩展点的依赖列表|

## Property task

`Ant` 默认内置了如下 `property`:

|属性|描述|
|---|---|
|ant.file|`build` 文件的绝对路径|
|ant.version|`Ant` 的版本|
|basedir|`basidir`|
|ant.java.version|`JDK` 版本|
|ant.project.name|项目的名字|
|ant.project.default-target|当前项目的默认 `target`|
|ant.project.invoked-targets|当前项目触发的以逗号分割的 `targets`|
|ant.core.lib|`Ant jar` 文件的绝对路径|
|ant.home|`Ant` 安装的 `home` 路径|
|ant.library.dir|`Ant` 库的 `home` 路径，一般是 `ANT_HOME/lib` 目录|

定义一个属性 `property`:

```xml
<?xml version="1.0"?>
<project name="Hello World Project" default="info">
  <property name="sitename" value="www.tutorialspoint.com"/>
  <target name="info">
    <echo>Apache Ant version is ${ant.version} - You are
    at ${sitename} </echo>
  </target>
</project>
```

## Property 文件

一般而言，Property 文件命名为 `build.properties`，但其实也没有硬性规定。你可以根据你自己的需要来命名: `build.properties.dev` 、`build.properties.test` 等

```xml
<?xml version="1.0"?>
<project name="Hello World Project" default="info">
  <property file="build.properties"/>
  <target name="info">
    <echo>Apache Ant version is ${ant.version} - You are
    at ${sitename} </echo>
  </target>
</project>
```

`build.properties` 的内容如下所示:

```
# The Site Name
sitename=www.tutorialspoint.com
buildversion=3.3.2
```

## 数据类型

`Ant` 提供了一系列的数据类型，更贴近而言，是一系列服务。

### 1 Fileset

Fileset 代表一系列的文件，它可以根据模式匹配来包含或排除指定的文件。

```xml
<fileset dir="${src}" casesensitive="yes">
  <include name="**/*.java"/>
  <exclude name="**/*Stub*"/>
</fileset>
```

### 2. Patternset

- **?**: 匹配一个字符
- **\***: 匹配零个或多个字符
- **\*\***: 递归地匹配零个或多个目录

```xml
<patternset id="java.files.without.stubs">
  <include name="src/**/*.java"/>
  <exclude name="src/**/*Stub*"/>
</patternset>
```

`patternset` 可以被重用:

```xml
<fileset dir="${src}" casesensitive="yes">
  <patternset refid="java.files.without.stubs"/>
</fileset>
```

### 3. Filelist

`filelist` 和 `fileset` 很相向，只是:

- 不支持通配符
- 可以同时作用于存在的/不存在的文件

```xml
<filelist id="config.files" dir="${webapp.src.folder}">
  <file name="applicationConfig.xml"/>
  <file name="faces-config.xml"/>
  <file name="web.xml"/>
  <file name="portlet.xml"/>
</filelist>
```

### 4. Filterset

使用 `filterset` 并结合 `copy` 任务，你可以替换所有文件中匹配模式的字符串:

```xml
<copy todir="${output.dir}">
  <fileset dir="${releasenotes.dir}" includes="**/*.txt"/>
  <filterset>
    <filter token="VERSION" value="${current.version}"/>
  </filterset>
</copy>
```

### 5. Path

`path` 经常被用来表示一个 `classpath`，`path` 中的 `entries` 以 `;` 或者 `:` 来区分，这些符号在运行时会被系统路径分隔符所取代。

```xml
<path id="build.classpath.jar">
  <pathelement path="${env.J2EE_HOME}/${j2ee.jar}"/>
  <fileset dir="lib">
    <include name="**/*.jar"/>
  </fileset>
</path>
```

## 编译项目

```xml
<?xml version="1.0"?>
<project name="fax" basedir="." default="build">
  <!-- 声明属性 -->
  <property name="src.dir" value="src"/>
  <property name="web.dir" value="war"/>
  <property name="build.dir" value="${web.dir}/WEB-INF/classes"/>
  <property name="name" value="fax"/>
  <!-- 包含 ${build.dir}/classes 和 *.jar 文件 -->
  <path id="master-classpath">
    <fileset dir="${web.dir}/WEB-INF/lib">
      <include name="*.jar"/>
    </fileset>
    <pathelement path="${build.dir}"/>
  </path>
  <!-- 创建文件夹 -->
  <target name="build" description="Compile source tree java files">
    <mkdir dir="${build.dir}"/>
    <!-- 执行 javac 命令 -->
    <javac destdir="${build.dir}" source="1.5" target="1.5">
      <src path="${src.dir}"/>
      <classpath refid="master-classpath"/>
    </javac>
  </target>
  <!-- 删除文件 -->
  <target name="clean" description="Clean output directories">
    <delete>
      <fileset dir="${build.dir}">
        <include name="**/*.class"/>
      </fileset>
    </delete>
  </target>
</project>
```

## 编译文档

- **sourcepath**: 源代码目录
- **sourcepathref**: 引用一个被 `path` 引用的路径
- **sourcefiles**: 指定以逗号分隔的单个文件
- **destdir**: 目标路径
- **packagenames**: 来指定需要生成文档的目录，以逗号分隔的包名
- **private, public, package, protected**: 只生成指定作用域的 java 类文档
- **group**: 将包分组

```xml
<target name="generate-javadoc">
  <javadoc packagenames="faxapp.*" sourcepath="${src.dir}"
           destdir="doc" version="true" windowtitle="Fax Application">
    <doctitle><![CDATA[= Fax Application =]]></doctitle>
    <bottom>
      <![CDATA[Copyright © 2011. All Rights Reserved.]]>
    </bottom>
    <!-- 分组 -->
    <group title="util packages" packages="faxapp.util.*"/>
    <group title="web packages" packages="faxapp.web.*"/>
    <group title="data packages" packages=
           "faxapp.entity.*:faxapp.dao.*"/>
  </javadoc>
  <echo message="java doc has been generated!" />
</target>
```

执行命令:

```bash
ant generate-javadoc
```

## 创建 jar 文件

- **jar** task: 创建 jar 文件

|属性|描述|
|---|---|
|basedir|Jar 文件的 base 路径|
|compress|压缩 Jar 文件|
|keepcompression|压缩整个 Jar 文件|
|destfile|Jar 文件的名字|
|duplicate|当发现有重复文件的时候应该怎么做:add\|preserve\|fail|
|excludes|排除某些文件|
|excludesfile|使用模式来排除某些文件|
|includes|包括某些文件|
|includesfile|使用模式来包括某些文件|
|update|当发现 Jar 文件存在时，覆盖掉它|

```xml
<!-- 排除了以 Test.class 结尾的文件 -->
<jar destfile="${web.dir}/lib/util.jar"
     basedir="${build.dir}/classes"
     includes="faxapp/util/**"
     excludes="**/Test.class"
     />
```

指定 `util.jar` 执行哪个文件:

```xml
<target name="build-jar">
  <jar destfile="${web.dir}/lib/util.jar"
       basedir="${build.dir}/classes"
       includes="faxapp/util/**"
       excludes="**/Test.class">
    <manifest>
      <attribute name="Main-Class"
                 value="com.tutorialspoint.util.FaxUtil"/>
    </manifest>
  </jar>
</target>
```

运行命令:

```bash
ant build-jar
```

## 生成 War 文件

`WAR` 文件，就像 `JAR` 文件似的，其实就是另外一种格式的 `ZIP` 文件. 所有适用于 `JAR` 任务的 `attributes` 同样适合于 `WAR` 任务

|属性|描述|
|---|---|
|webxml|`web.xml` 文件|
|lib|A grouping to specify what goes into the `WEB-INF\lib` 文件夹|
|classes|A grouping to specify what goes into the `WEB-INF\lib` 文件夹|
|metainf|指定生成 `MANIFEST.MF` 文件的指令|

```xml
<target name="build-war">
  <!-- JSP, CSS, javascript -->
  <war destfile="fax.war" webxml="${web.dir}/web.xml">
    <fileset dir="${web.dir}/WebContent">
      <include name="**/*.*"/>
    </fileset>
    <lib dir="thirdpartyjars">
      <exclude name="portlet.jar"/>
    </lib>
    <classes dir="${build.dir}/web"/>
  </war>
</target>
```

执行命令:

```bash
ant build-war
```

## 打包应用

## 部署引用

## 参考

- [ant_tutorial](https://www.tutorialspoint.com/ant/ant_tutorial.pdf)
