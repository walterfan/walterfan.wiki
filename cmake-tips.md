# 常用指令
1. aux_source_directory：添加源代码文件夹
2. include_directories：包含头文件目录
3. link_directories：包含库文件目录
4. target_link_libraries：链接具体库文件
5. add_executable：使用指定的源文件来生成目标可执行文件
6. find_package：获取整个依赖包的头文件包含路径、库路径、库名字、版本号等
7. pkg_search_module：第三方库，功能类似 find_package


# judge platform

```
if (APPLE)
  message("it is macos")
elseif(WIN32)
  message("it is win32")
elseif(UNIX)
  message("it is unix")
endif()

```