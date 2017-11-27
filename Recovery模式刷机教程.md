此文档以华为P8lite为例简单介绍介绍如何在recovery下刷机。
## 一、将ROM包复制到SD卡根目录。（或手机内置存储根目录）
## 二、解锁Bootloader
**如果你已解锁可跳过此步**
### １.申请解锁码（FOR HUAWEI）
#### １.１申请条件：
* 有华为云帐号；
* 你的华为云账号必须在你想要解锁的手机上使用满两周；
* 你的同一个华为云账号一年只能申请两部机器的解锁码；
#### １.２申请地址：
[https://www.emui.com/cn/plugin/unlock/index](https://www.emui.com/cn/plugin/unlock/index)
### 2.解锁Bootloader
* 下载解锁工具：[http://pan.baidu.com/s/1dF1pE61](http://pan.baidu.com/s/1dF1pE61) 密码：pgqv
* 先安装里面的驱动
* 关机状态下连接电脑并按住电源键及音量下键出现华为logo时松开，这时手机进入Bootloader。
![huawei_bootloader](https://github.com/NESPTchnology/Flyme6-devices-p8lite/images/huawei_bootloader.jpg)
* 运行华为一键解锁工具，进行解锁。(_不会的话百度一下，不再赘述_)
## 三、刷入REC（TWRP）
* 如果你已经在fastboot模式下，则此步可以跳过
* 打开USB调试、保持唤醒状态（设置-开发人员选项，连续点击版本号即会出现“开发人员选项”）'或者在关机状态下连接电脑并按住电源键及音量下键进入Fastboot'
![huawei_bootloader.jpg](https://github.ocm/NESPTchnology/Flyme6-devices-p8lite/images/huawei_bootloader.jpg)
* 下载REC For P8Lite（ALE-TL00）：[http://pan.baidu.com/s/1dE0YVqp](http://pan.baidu.com/s/1dE0YVqp) 密码：vc6t
* 解压zip包，运行“双击安装.bat”
* 输入`１并按回车`，进行安装TWRP。
## 四、刷入ＲＯＭ
* 彻底关机状态，音量上键、开机键同时按住然后出现华为标志后松手，自动进入recovery界面
* 点击清除，滑动按钮选择清除
* 后点击安装，选择ROM包，安装刷机包。**（如果你的刷机包是放在内置储存，你要点击选择存储器选择内置存储）**
