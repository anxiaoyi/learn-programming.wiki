## 简介

- **GCC**: GNU C Compiler => GNU Compiler Collection

## 1 编译

### 编译单个文件:

```bash
gcc -Wall hello.c -o hello
```

---

- **-o**: 指明输出文件
- **-Wall**: 开启所有编译警告信息

### 编译多个文件:

```bash
gcc -Wall main.c hello_fn.c -o newhello
```

---

### 只编译修改的文件:

```bash
gcc -Wall -c main.c
gcc -Wall -c hello_fn.c
gcc main.o hello_fn.o -o hello
```

- **-c**: 编译为 object 文件, 生成 main.o

注意 object 文件链接的顺序 ( `main.o` 调用 `hello_fn.o` ):

```bash
gcc main.o hello_fn.o -o hello
```

而不是 (错误):

```bash
gcc hello_fn.o main.o -o hello
```

---

### 链接外部库:

系统库一般存放在:

- `/usr/lib` or `/usr/lib64`
- `/lib` or `/lib64`

```bash
gcc -Wall calc.c /usr/lib/libm.a -o calc
```

```bash
gcc -Wall calc.c -lm -o calc
```

- **-l**: 链接库
- **-lNAME**: 在标准路径下寻找 **libNAME.a** 库

这样的链接顺序是不行的:

```bash
gcc -Wall -lm calc.c -o calc
```

## 2 常用编译参数

GCC 默认搜索头文件路径:

- `/usr/local/include/`
- `/usr/include/`

默认搜索库文件:

- `/usr/local/lib/`
- `/usr/lib/`

参数:

- **-I**: 从头部增加头文件搜索路径
- **-L**: 从头部增加库搜索路径

举例:

```bash
gcc -Wall -I/opt/gdbm-1.8.3/include -L/opt/gdbm-1.8.3/lib dbmain.c -lgdbm
```

---

- **C_INCLUDE_PATH**: C 头文件
- **CPLUS_INCLUDE_PATH**: C++ 头文件
- **LIBRARY_PATH**: 库文件

```bash
C_INCLUDE_PATH=.:/opt/gdbm-1.8.3/include:/net/include
LIBRARY_PATH=.:/opt/gdbm-1.8.3/lib:/net/lib
```

- **.**: 当前路径
- **-I** 和 **-L**: 都可以重复

```bash
gcc -I. -I/opt/gdbm-1.8.3/include -I/net/include
    -L. -L/opt/gdbm-1.8.3/lib -L/net/lib .....
```

---

动态库默认搜索路径:

- `/usr/local/lib`
- `/usr/lib`

或者添加环境变量:

- **LD_LIBRARY_PATH**

```bash
gcc -Wall -static -I/opt/gdbm-1.8.3/include/
    -L/opt/gdbm-1.8.3/lib/ dbmain.c -lgdbm
```

- **-static**: 强制静态链接, 避免使用动态库:

```bash
gcc -Wall -static -I/opt/gdbm-1.8.3/include/
    -L/opt/gdbm-1.8.3/lib/ dbmain.c -lgdbm
```

使用静态链接库:

```bash
gcc -Wall -static -I/opt/gdbm-1.8.3/include/
    -L/opt/gdbm-1.8.3/lib/ dbmain.c -lgdbm
```

使用动态链接库:

```bash
gcc -Wall -I/opt/gdbm-1.8.3/include
    dbmain.c /opt/gdbm-1.8.3/lib/libgdbm.so
```

---

- **-ansi**: 禁止 GNU 对于 C语言 标准扩展
- **-pedantic**: 禁止所有 GNU C 扩展
- **-std=c89**
- **-std=c99**

## 参考

- [《An Introduction to GCC》]
