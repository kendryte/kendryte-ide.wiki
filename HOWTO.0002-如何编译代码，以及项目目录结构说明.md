# 开始你的项目
要用IDE编译你的代码，你至少需要：
* 打开一个文件夹（文件→打开文件夹），此时底部状态栏应该是蓝的，而不是紫的
* 这个文件夹里抱括你写的所有代码，但建议把代码放到一个子文件夹里，就像官方示例那样
* 在你打开的文件夹里创建一个文件“kendryte-package.json”
* 然后按下面的说明写好这个文件

# kendryte-package.json 内容
初始状态：（可以直接粘贴到刚创建的kendryte-package.json里）
```json
{
  "$schema": "vscode://schemas/CMakeLists"
}
```
可用的字段：

| 字段 | 类型 | 说明 |
| ----:|:---- |:---- |
|name|字符串|你的项目名称，同时是编译结果的文件名，只能用数字、字母、下划线、减号|
|version|字符串|你的项目的版本，例如："1.2.3"|
|type|二选一|`excutable` 或 `library`，根据项目实际类型选择|
|source|字符串数组|文件路径匹配字符串，CMake根据这个找到你的代码|
|include|字符串数组|一组文件夹路径，会添加到**全局**C/C++包含路径中。如果项目类型是`library`，则导出的`.h`文件应该出现在这些目录中|
|dependency|字符串Map|依赖包ID对下载链接的映射。下载链接也可以是版本号|
|definitions|字符串Map|编译的时候转换成`#define`，具体看下面说明。*这里定义的值可以被父项目覆盖*|
|properties|字符串Map|生成调用 CMake 的 `set_target_properties` 函数|
|extraList|字符串|一个文件路径，生成`cmakelists.txt`的时候，它的内容会被添加进去|
|c_flags|字符串数组|给`gcc`的选项|
|cpp_flags|字符串数组|给`g++`的选项|
|c_cpp_flags|字符串数组|同时给`gcc`和`g++`的选项|
|link_flags|字符串数组|给`ld`的选项|
|ld_file|字符串|ld文件的路径|
|entry|字符串|示例项目用的一个字段，示例从包管理器里下载以后它会被打开|
|exampleSource|字符串数组|没有实际作用，仅仅是`library`项目的一个数据|
