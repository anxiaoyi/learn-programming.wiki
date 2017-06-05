## 简介

- **GCC**: GNU C Compiler => GNU Compiler Collection

## 编译

编译单个文件:

```bash
gcc -Wall hello.c -o hello
```

---

- **o**: 指明输出文件
- **Wall**: 开启所有编译警告信息

编译多个文件:

```bash
gcc -Wall main.c hello_fn.c -o newhello
```

---

只编译修改的文件:

```bash
gcc -Wall -c main.c
gcc -Wall -c hello_fn.c
gcc main.o hello_fn.o -o hello
```

- **c**: 编译为 object 文件, 生成 main.o

注意 object 文件链接的顺序 ( `main.o` 调用 `hello_fn.o` ):

```bash
gcc main.o hello_fn.o -o hello
```

而不是 (错误):

```bash
gcc hello_fn.o main.o -o hello
```

---

系统库一般存放在:

- `/usr/lib` or `/usr/lib64`
- `/lib` or `/lib64`

```bash
gcc -Wall calc.c /usr/lib/libm.a -o calc
```

```bash
gcc -Wall calc.c -lm -o calc
```

- **l**: 链接库
- **lNAME**: 在标准路径下寻找 **libNAME.a** 库

这样的链接顺序是不行的:

```bash
gcc -Wall -lm calc.c -o calc
```

## 参考

- [《An Introduction to GCC》]
