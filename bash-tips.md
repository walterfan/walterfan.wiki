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