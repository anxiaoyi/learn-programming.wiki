# Gradle

```bash
./gradlew <task>
```

`Wrapper` 不用你安装 Gradle，每一个 `Wrapper` 都和一个特定版本的 Gradle 绑定在一起，为你的项目生成一个 `Wrapper`:

```bash
gradle wrapper
```

---

每一个 `Gradle build` 都由一个或者多个 `projects` 组成，每一个 `projects` 都由一个或者多个 `tasks` 组成

---

**`Project` 属性**:

|名称|类型|默认值|
|---|---|---|
|`project.name`|String|项目目录的名称|
|`project.path`|String|项目的绝对路径|
|`project.description`|String|项目的描述|
|`project.projectDir`|File|包含了 build 脚本的目录|
|`project.buildDir`|File|`projectDir/build`|
|`project.group`|Object|unspecified|
|`project.version`|Object|unspecified|
|`project.ant`|AntBuilder|`AntBuilder` 接口|

举例:

```groovy
task printProject << {
    println name
    println project.name
    println "${project.name}"
    println "Project name: " + "${project.name}"
}
```

遍历举例:

```groovy
task numbers << {
    (1..4).each {
        number ->
        def squared = number * number
        println "Square of ${number} = ${squared}"
    }
}
```

---

**本地变量用 `def` 声明**:

```groovy
def dest = "dest"
task copy(type: Copy) {
    from "source"
    into dest
}
```

**动态变量**:

```groovy
```

---

使用 extra 属性:

```groovy
ext {
    springVersion = "3.1.0.RELEASE"
}

task printProperties {
    doLast {
        println springVersion
     }
}
```

---

**Any method or property defined in a project build script is also visible to all the sub-projects**. You can use this to define common configurations, and to extract build logic into methods which can be reused by the sub-projects.

**定义一个方法**:

```groovy
def getSrcDir(project) {
    return project.file(srcDirName)
}
```

---

**Groovy 插件**:

The Groovy plugin extends the Java plugin to add support for Groovy projects.

```groovy
apply plugin: 'groovy'
apply plugin: 'maven'
```

需要添加依赖的 Groovy 项目需要显示声明一个 Groovy 依赖，用以进行编译 Groovy 等作用:

```groovy
repositories {
    mavenCentral()
}

dependencies {
    compile 'org.codehaus.groovy:groovy-all:2.4.7'
}
```

---

**拷贝文件**:

```
task copyFiles(type: Copy) {
    // Copy directory
    from 'from'
    // Copy file
    from 'README.txt'
    include '**/*.xml', '**/*.txt'
    exclude 'INSTALL.txt'
    into 'target'
}
```

---

使用 **`buildscript {}` 脚本块**，可以配置 `repository` 的位置以及 `classpath` 依赖

```groovy
buildscript {
    repositories {
        maven {
            url 'file:../lib'
        }
    }
    dependencies {
        classpath 'org.akhikhl.gretty:gretty:1.4.0'
    }
}
```

--- 

使用 **`allprojects {}` 脚本块** 来对所有的项目都声明任务和属性

```groovy
allprojects {
    task printInfo << {
        println "This is ${project.name}"
    }
}
```

---

使用 **`subprojects {}` 脚本块** 来针对**子项目**，不包括主项目

```
subprojects {
    task printInfo << {
        println "This is ${project.name}"
    }
}
```

注意，如果已经在 `allprojects` 中指定了 `printInfo` 任务，那么 `subprojects` 里面的就不能使用 `task` 关键字了，必须要把 `task` 关键字去掉，才能编译通过，`project` 也一样

---

使用 **`project` 脚本块** 指定单个项目:

```groovy
project(':flower-project') {
    task printInfo << {
        println 'Hello'
    }
}
```

---

编译多个工程

![](assets/Gradle/17-06-19-21:41:06_663_850.png)

在 `settings.gradle` 文件中指明:

```groovy
include 'common', 'services:sample', 'web'
```
