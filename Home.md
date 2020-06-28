[![Build Status](https://travis-ci.org/Violin9906/my-ime2.svg?branch=master)](https://travis-ci.org/Violin9906/my-ime2)
![GitHub](https://img.shields.io/github/license/Violin9906/my-ime2)
![Language](https://img.shields.io/badge/language-Javascript-yellow.svg)
![OS](https://img.shields.io/badge/OS-ChromeOS-red.svg)
![GitHub release (latest by date)](https://img.shields.io/github/v/release/Violin9906/my-ime2)
![GitHub last commit](https://img.shields.io/github/last-commit/Violin9906/my-ime2)
![GitHub issues](https://img.shields.io/github/issues-raw/Violin9906/my-ime2)
![GitHub All Releases](https://img.shields.io/github/downloads/Violin9906/my-ime2/total)
![GitHub stars](https://img.shields.io/github/stars/Violin9906/my-ime2)

欢迎使用My-IME 2！这个项目目前还在开发中，您可以在dev分支下查看最新的进度，欢迎提交Issues和PR。

## Download
请前往[Releases Page](https://github.com/Violin9906/my-ime2/releases)下载。文件为zip压缩文件格式，请解压后在Chrome OS扩展程序设置中打开开发者设置，选择“加载已解压的扩展程序”，选择解压后的文件夹即可。

*关于Releases版本的说明：Releases页发布三种版本：正式版、预发布版和开发版，分别与master, prerelease和dev分支同步。区别在于，开发版在自动构建时选择的编译选项是`build:dev`，因此可以在开发者控制台中看到完整的程序源代码，便于定位问题和调试。开发版中有可能包含严重BUG，甚至无法正常运行，建议有一定Javascript基础的用户下载尝鲜，并及时将遇到的问题在Issues页面反馈；预发布版和正式版的构建选项均为`build`，因此在开发者控制台中只能看到webpack打包后的代码，可读性较差。一般来说，预发布版中不会有重大缺陷，程序基本可以正常运行，在预发布版推出一段时间后如果没有收到重大缺陷的反馈，将推入master分支发行正式版。开发版的文件名后有-dev后缀，预发布版有-pre后缀，正式版直接用版本号命名。*

## 特性
### 已实现的功能
* 连续的单字输入

### 即将实现的功能
* 更多配置选项
* 更多双拼方案的支持

### 待解决的问题
* JSON格式的中文词库
* 实现智能组词

## 已知Bug
请查看[Issues页面](https://github.com/Violin9906/my-ime2/issues)

## 如何贡献
在我处理完这个屎山一样的代码之前，还请各位耐心等待吧。等初步成型以后我会放出词库和双拼方案等的API，到时候大家就可以编写自己的词库和双拼方案了。**如果各位想要提交PR的话，请务必提交到dev分支，不要提交到prerelease分支或master分支。**

## 致谢
感谢各位对这个项目的关注和支持！虽然我已经把我的二手chromebook给三手卖掉了，不过为了你们我会继续把My-IME写下去的！特别感谢Yzzi提供的图标设计！

## 联系作者
欢迎加入QQ群**1132245721**，或邮件联系[violinwang@mail.ustc.edu.cn](mailto:violinwang@mail.ustc.edu.cn)。
