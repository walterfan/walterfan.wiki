# sed 的工作方式 

sed 实用工具按顺序逐行将文件读入到内存中。然后，它执行为该行指定的所有操作，并在完成请求的修改之后将该行放回到内存中，以将其转储至终端。完成了这一行上的所有操作之后，它读取文件的下一行，然后重复该过程直到它完成该文件。如同前面所提到的，默认输出是将每一行的内容输出到屏幕上。在这里，开始涉及到两个重要的因素—

*  首先，输出可以被重定向到另一文件中，以保存变化；
*  第二，源文件（默认地）保持不被修改。sed 默认读取整个文件并对其中的每一行进行修改。不过，可以按需要将操作限制在指定的行上。

# 语法 

```bash

sed [options] '{command}' [filename]
```


## 替换命令 

sed 实用工具以及其它任何类似的编辑器的最常用的命令之一是用一个值替换另一个值。用来实现这一目的的操作的命令部分语法是：

```
sed -e "s/<source-string>/<replacement-string>/ig" <input-file> >> <output-file>
```

例如将 "tiger" 修改为 "wolf"：

```

$ echo The tiger cubs will meet on Tuesday after school | sed 's/tiger/wolf/'
 1.  The wolf cubs will meet on Tuesday after school
```

# Examples
* 替换文件中的字符串

```sh

sed -i 's/old_string/new_string/g' input_file
```

* 删除文件中指定行数范围的内容
```
sed -i <file> -re '<start>,<end>d'
```