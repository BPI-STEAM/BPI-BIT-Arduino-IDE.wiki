![logo](./Image/logo.jpg)

# Arduino IDE安装库

以下方法以Windows 10系统为例，其他系统的安装方法于此类似。

## 0. Arduino IDE 安装库方法1(通过Arduino IDE`管理库`工具)

依次点开`项目`>`加载库`>`管理库`(默认快捷键`Ctrl+Shift+I`)

![step a-1](./Image/Install_Lib_1.png)

打开`库管理器`之后，等待下方的进度条加载完成，然后可以在上方的过滤框添加过滤关键字，点选需要安装的库后，在条目右下角点击安装即可。

![step a-2](./Image/Install_Lib_2.png)

## 1. Arduino IDE 安装库方法2(通过Arduino IDE安装ZIP库)

依次点开`项目`>`加载库`>`添加.ZIP库`

![step b-1](./Image/Install_Lib_3.png)

选择已经下载好的库文件的ZIP压缩包，然后点击打开。

![step b-2](./Image/Install_Lib_4.png)

## 2. Arduino IDE 安装库方法3(直接复制库文件夹至`libraries`目录)

`libraries`目录存放地址一般为：`C:\Users\yelv1\Documents\Arduino`，可以在Arduino IDE里查看，依次打开`文件`>`首选项`

![step c-1](./Image/Install_Lib_5.png)

在首选项对话框内

![step c-2](./Image/Install_Lib_6.png)

将整个库的github上托管的仓库目录复制进去即可

![step c-3](./Image/Install_Lib_7.png)