# Overview 
 *  awk的处理文本和数据的方式是这样的，它逐行扫描文件，从第一行到最后一行，寻找匹配的特定模式的行，并在这些行上进行你想要的操作。如果没有指定处理动作，则把匹配的行显示到标准输出 (屏幕)，如果没有指定模式，则所有被操作所指定的行都被处理

例如: 只显示文件名

```
ls -l *.md|awk '{ print  $9}'
```
# 内建变量

```
AWK的内建变量包括域变量，例如$1, $2, $3，以及$0。这些变量给出了记录中域的内容。 内建变量也包括一些其他变量:
NR: 已输入记录的条数。
NF: 当前记录中域的个数。记录中最后一个域可以以$NF的方式引用。
FILENAME: 当前输入文件的文件名。
FS: “域分隔符”，用于将输入记录分割成域。其默认值为“空白字符”，即空格和制表符。FS可以替换为其它字符，从而改变域分隔符。
RS: 当前的“记录分隔符”。默认状态下，输入的每行都被作为一个记录，因此默认记录分隔符是换行符。
OFS: “输出域分隔符”，即分隔print命令的参数的符号。其默认值为空格。
ORS: “输出记录分隔符”，即每个print命令之间的符号。其默认值为换行符。
OFMT: “输出数字格式”(Format for numeric output)，其默认值为"%.6g"。
```

# awk 命令格式和选项

```
awk [ -F re] [parameter...] ['prog'] [-f progfile][in_file...]
```

##  awk 的语法有两种形式

```

awk [options] 'script' var=value file(s)
awk [options] -f scriptfile var=value file(s)
```

==  命令选项 ==
 *  -F fs or --field-separator fs

    指定输入文件折分隔符，fs是一个字符串或者是一个正则表达式，如 -F:。
 *  -v var=value or --asign var=value

    赋值一个用户定义变量。
 *  -f scripfile or --file scriptfile

    从脚本文件中读取awk命令。
 *  -mf nnn and -mr nnn

    对nnn值设置内在限制，-mf选项限制分配给nnn的最大块数目；-mr选项限制记录的最大数目。这两个功能是Bell实验室版awk的扩展功能，在标准awk中不适用。
 *  -W compact or --compat, -W traditional or --traditional

    在兼容模式下运行awk。所以gawk的行为和标准的 awk完全一样，所有的awk扩展都被忽略。
 *  -W copyleft or --copyleft, -W copyright or --copyright

    打印简短的版权信息。
 *  -W help or --help, -W usage or --usage

    打印全部awk选项和每个选项的简短说明。
 *  -W lint or --lint

    打印不能向传统unix平台移植的结构的警告。
 *  -W lint-old or --lint-old

    打印关于不能向传统unix平台移植的结构的警告。
 *  -W posix

    打开兼容模式。但有以下限制，不识别：\x、函数关键字、func、换码序列以及当fs是一个空格时，将新行作为一个域分隔符；操作符**和**=不能代替^和 ^=；fflush无效。
 *  -W re-interval or --re-inerval

    允许间隔正则表达式的使用，参考(grep中的Posix字符类)，如括号表达式 [[:alpha:]]。
 *  -W source program-text or --source program-text

    使用program-text作为源代码，可与-f命令混用。
 *  -W version or --version

    打印bug报告信息的版本

# Example
```

 1.  显示文件myfile中的行号和第3字段：
$awk '{printf"%03d%s\n",NR,$1}' myfile

 1. 显示文本文件mydoc匹配（含有）字符串"sun"的所有行。
$awk '/sun/{print}' mydoc

 1.  它将显示第一个匹配Sun或sun的行与第一个匹配Moon或moon的行之间的行，并显示到标准输出上。
$awk '/[Ss]un/,/[Mm]oon/ {print}' myfile


```
