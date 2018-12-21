# To start a project
To make IDE compile your code, you are required to:
* Open a folder (File Menu→Open Folder). In this state, bottom status bar will becomes blue, not purple.
* This folder must contains all your code. Recommend to store your code inside a sub directory, like official examples.
* Create a file named as "kendryte-package.json" in the root of your opened folder.
* Edit this file. (see below)

# content of kendryte-package.json
Initial content should be: (paste this into empty kendryte-package.json)
```json
{
  "$schema": "vscode://schemas/CMakeLists"
}
```
Available fields:

| Field | Type | Description |
| ----:|:---- |:---- |
|name|String|name of your project and exe/lib name, only allow to use alphanumeric, `_`, `-`|
|version|String|Your package version, like "1.2.3"|
|type|Selection|Set to `excutable` or `library` based on your project type|
|source|String Set|Array of file path globs, cmake will find source from these path|
|include|String Set|Array of folder path, add to c/c++ include path. When your project is a library, your exported `.h` should be placed inside one of this folders|
|dependency|String Map|An ID to "download url" map, download url can be version number if download from package registry. (See below)|
|definitions|String(or Number) Map|Key value pairs in this object will becomes `#define` during compile. When the key ends with `:RAW`, or the value is a number, the value will not wrapped with double quotes. *The value can be overwrite from parent project*|
|properties|String Map|Key value pairs in this object will add to CMake `set_target_properties` function|
|extraList|String|A file path, it's content will merge into generated `cmakelists.txt` file|
|c_flags|String Set|Flags pass to `gcc`|
|cpp_flags|String Set|Flags pass to `g++`|
|c_cpp_flags|String Set|Flags pass both to `gcc` and `g++`|
|link_flags|String Set|Flags pass to `ld`|
|ld_file|String|File path to a ld file|
|entry|String|Only used by example projects, this file will opened when example downloaded|
|exampleSource|String Set|No real effect, only a meta tag of library project|

