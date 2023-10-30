# clean files

```
#!/bin/bash

folder_path="/path/to/your/folder"  # Replace with the actual folder path
target_size=$((1024*1024*1024))  # 1GB in bytes

if [ -d "$folder_path" ]; then
    while [ $(du -sb "$folder_path" | cut -f1) -ge $target_size ]; do
        oldest_files=$(find "$folder_path" -type f -exec stat --format="%Y %n" {} \; | sort -n | head -n 10 | awk '{print $2}')
        if [ -z "$oldest_files" ]; then
            echo "No more files to delete."
            break
        fi

        for file in $oldest_files; do
            rm "$file"
            echo "Removed: $file"
        done
    done

    echo "Cleaning complete."
else
    echo "Folder not found: $folder_path"
fi

```


# Basic

## 流程控制

流程控制结构分为三种，分别用来完成顺序，分支，循环的功能，从而提高工作效率。

### 条款
1. 各种结构的条件，使用方括号`[ ]`包裹，并且紧挨着两侧括号各有一个空格。

## 顺序语句
最普通的情况就是顺序执行了，一行一行的。没什么可说的。

但是有两点可以注意一下：分号(;)和反斜杠(\)

### 分号
与C语言不同，Bash不要求每句话都以分号结尾。但是有时候如果两个或多个语句写在了同一行，就需要用分号来分隔，以避免解释器将之视为一条语句。

### 反斜杠
这里的反斜杠，我不是指的输出的时候进行转义作用的反斜杠。而是在编程的时候如果一行写不下，可以在不引起起义的情况下，加上一个反斜杠。这样上下两行就合成了一条语句。

## test语句
### 整数
整数之间的测试就是两个整数间的关系运算。
bash与其他语言不同，关系运算没有使用大于号*>*，小于号*<*,等于号==。
主要是因为大于小于号具有重定向的意义，故不能再用来比较大小。
可以用`=`来比较是否相等，但是等号前后一定要有空格，否则就视作一个字符串了。
共有六种：

| 选项 |  描述  |英文全称
|:------:|:------:|:------:
|-eq     |等于    |**equal**
| -gt    |大于    |**greater than**
|-lt     |小于    |**less than**
| -ne    |不等于  |**not equal**
| -ge    |大于等于|**greater or equal**
| -le    |小于等于|**less or equal**

#### 字符串
|用法|描述|
|:--:|----|
|test str1 = str2|测试是否相等|
|test str1 != str2|测试是否不等|
|test str1 \\< str2|字典序str1是否在str2之后|
|test str1 \\> str2|字典序str1是否在str2之前|
|test str1|如果不为空返回1|
|test -n str1|如果不为空返回1|
|test -z str1|如果是空串，返回1|

### 文件

|选项|描述|
|:--:|----|
|d|是否为目录|
|f|是否为普通文件|
|x|是否有执行权限|
|r|是否有读权限|
|w|是否写读权限|
|e|是否存在|
|s|大小是否为0|
|c|是否为字符设备文件|
|b|是否为块设备文件|
|L|是否为符号链接|

### 逻辑操作
* -a 逻辑与
* -o 逻辑或
* !  逻辑非

## 分支语句
>>Bash中，独具特色的是，分支语句的块作用域，大量使用了`反语`。这里的反语，不是指的反义词，而是指的单词字面上的反转。

## if语句
常见选择结构。
```bash
if [ $a -eq $b];then
  echo "a,b相等"
else
  echo "a,b不相等"
fi
```
另外bash中的else if写作`elif`
>MATLAB中else if写作`elseif`
### =，==
可以用=和==来比较字符串是否相同。此时符号两边可以有空格，也可以无空格。  
但是不能一边有空格，另一边没有空格。


## case语句
bash中没有switch...case语句，取而代之的是case...in语句。
```bash
read -p "Input g:" g
echo -n "g=$g:  "
case $((g/10)) in       #分数除以10
    10|9) echo "A";;    #10或9
    8) echo "B";;
    7) echo "C";;
    6) echo "D";;
    *) echo "E"
esac
```
上面代码完成的功能就是根据学生分数输出其等级。

## 表达式

### 算术表达式
```
$ ((foo = 5 + 5))
$ echo $foo
10
```

## 循环语句
>>bash中也是for循环和while循环，其块作用域(即`循环体`)采用do...done的形式。

### while语句
计算1到100的和
```bash
sum=0
i=1
while [ $i -le 100 ]
do
    let sum+=$i
    let i++
done
echo "其和是 $sum"
```

# Tool
* https://github.com/koalaman/shellcheck

# Reference
* https://missing-semester-cn.github.io/2020/shell-tools/

# 特殊字符
```
$0 - 脚本名
$1 到 $9 - 脚本的参数。 $1 是第一个参数，依此类推。
$@ - 所有参数
$# - 参数个数
$? - 前一个命令的返回值
$$ - 当前脚本的进程识别码
!! - 完整的上一条命令，包括参数。常见应用：当你因为权限不足执行命令失败时，可以使用 sudo !!再尝试一次。
$_ - 上一条命令的最后一个参数。如果你正在使用的是交互式 shell，你可以通过按下 Esc 之后键入 . 来获取这个值。
```

# 短路运算符

短路[运算符](https://en.wikipedia.org/wiki/Short-circuit_evaluation)（short-circuiting） 同一行的多个命令可以用 ; 分隔。
程序 true 的返回码永远是0，false 的返回码永远是1。

```
false || echo "Oops, fail"
# Oops, fail

true || echo "Will not be printed"
#

true && echo "Things went well"
# Things went well

false && echo "Will not be printed"
#

false ; echo "This will always run"
# This will always run
```

# 以变量的形式获取一个命令的输出

* $( CMD )

```
#!/bin/bash

echo "Starting program at $(date)" # date会被替换成日期和时间

echo "Running program $0 with $# arguments with pid $$"

for file in "$@"; do
    grep foobar "$file" > /dev/null 2> /dev/null
    # 如果模式没有找到，则grep退出状态为 1
    # 我们将标准输出流和标准错误流重定向到Null，因为我们并不关心这些信息
    if [[ $? -ne 0 ]]; then
        echo "File $file does not have any foobar, adding one"
        echo "# foobar" >> "$file"
    fi
done
```
# 查找文件

```
# 查找所有名称为src的文件夹
find . -name src -type d
# 查找所有文件夹路径中包含test的python文件
find . -path '*/test/*.py' -type f
# 查找前一天修改的所有文件
find . -mtime -1
# 查找所有大小在500k至10M的tar.gz文件
find . -size +500k -size -10M -name '*.tar.gz'
```
* 查找并执行操作

```
# 删除全部扩展名为.tmp 的文件
find . -name '*.tmp' -exec rm {} \;
# 查找全部的 PNG 文件并将其转换为 JPG
find . -name '*.png' -exec convert {} {}.jpg \;
```

# 查找内容

* grep 
- -C ：获取查找结果的上下文（Context)
- -v 将对结果进行反选（Invert）

```
grep plot --include="*.py" -r .|grep -v import
```
* rg

```
# 查找所有使用了 requests 库的文件
rg -t py 'import requests'
# 查找所有没有写 shebang 的文件（包含隐藏文件）
rg -u --files-without-match "^#!"
# 查找所有的foo字符串，并打印其之后的5行
rg foo -A 5
# 打印匹配的统计信息（匹配的行和文件的数量）
rg --stats PATTERN
```

# use diff and patch

* 为一个文件的修改生成补丁
```
diff -u original_file modified_file > file_change.patch
```
* 为一个目录的修改生成补丁
```
diff -aNru origin_dirs modified_dirs > folder_change.patch
```
* 应用补丁
```
path -Np1 file_change.patch
```

注: -N 忽略陈旧或已经应用过的补丁

# Reference
* https://wangdoc.com/bash/arithmetic