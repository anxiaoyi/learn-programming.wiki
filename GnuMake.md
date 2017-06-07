## 1 怎样编写一个简单 Makefile

- **`make`**: 自动化编译打包过程，`make` 定义了一张用来描述源代码、中间文件和可执行文件之间关系的语言，也可以处理用户传递的参数、宏等，这种描述关系一般保存到一个名为 `makefile` 的文件中

```makefile
hello: hello.c
    gcc hello.c -o hello
```

然后执行命令:

```bash
make
```

如果你从命令行传递了一个 target 参数过来，那么将会编译 target，否则将会寻找第一个它遇见的 target，称之为 default target

### Targets and Prerequisites

```makefile
target: prereq1, prereq2
    commands
```

将 `foo.c` 编译为 `foo.o`:

```makefile
foo.o: foo.c foo.h
    gcc -c foo.c
```

### 依赖检查

```makefile
count_words: count_words.o lexer.o -lfl
    gcc count_words.o lexer.o -lfl -ocount_words
count_words.o: count_words.c
    gcc -c count_words.c
lexer.o: lexer.c
    gcc -c lexer.c
lexer.c: lexer.l
    flex -t lexer.l > lexer.c
```

- **-lfl**: 表示链接系统库 `libfl.so` 或 `libfl.a`

### 最小化重编译

`make` 会根据文件的最近修改时间来决定哪些 target 不需要重新编译了

### Invoking make

`make` 文件通常可以命名为:

- `makefile`
- `Makefile`
- `GNUMakefile`

```
make target
make target --just-print
make target -n
```

- **--just-print**: 显示 `make` 将会执行哪些命令，但并不真的执行
- **-n**: 同 **`--just-print`**

### 基础 Makefile 格式

```makefile
target1 target2 target3: prerequisite1 prerequisite2
    command1
    command2
    command3
```

- **#**: `make` 的注释
- **\**: 比较长的行，使用反斜杠来继续下一行编写
