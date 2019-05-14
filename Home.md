
南琴浪编辑了这个页面 on 20 Jul 2018 · 4次修订
Debian＆CentOS的魔改BBR一键脚本
概述
魔改BBR一键脚本，包含Debian && CentOS两个版本。

此文所述版本，仅适用于KVM的Debian 7+（32/64位）或CentOS 6+（64位）。

OpenVZ请右转lkl-haproxy或lkl-rinetd分支。

BBR是出自谷歌员工之手的应用于Linux内核中的拥塞控制技术。关于拥塞控制技术，可以参看我之前的一篇帖子：也谈TCP拥塞控制技术与BBR的加速原理

本项目Github地址：https：//github.com/tcp-nanqinlang/general

开始使用
这个是新手简装版本，只需运行脚本第一项+重启+运行脚本第二项。一般用户只需使用此版本，并建议使用该版本。此版本不需要编译的过程，直接安装v4.10.2内核。

＃ Debian的7+ 
＃傻瓜
wget https://github.com/tcp-nanqinlang/general/releases/download/3.4.2.1/tcp_nanqinlang-fool-1.3.0.sh
bash tcp_nanqinlang-fool-1.3.0.sh
这个是进阶版本。提供自定义内核版本功能，只建议有用户自己指定安装的内核的版本需求的用户使用，例如你想安装v4.12.10版本的内核，就需要使用这个版本。目录此版本脚本提供linux内核v4.9.3 ~ v4.14.32支持。

＃ Debian的7+ 
＃亲
wget https://github.com/tcp-nanqinlang/general/releases/download/3.4.2.1/tcp_nanqinlang-pro-3.4.2.1.sh
bash tcp_nanqinlang-pro-3.4.2.1.sh
的英文这个CentOS平台个人文库的版本，仍未确定为正式版，请勿在重要环境使用。

＃ CentOS的6/7 
＃只有64位
wget https://raw.githubusercontent.com/tcp-nanqinlang/general/master/General/CentOS/bash/tcp_nanqinlang-1.3.2.sh
bash tcp_nanqinlang-1.3.2.sh
使用说明
出现四个选项供以选择：

安装内核
必须使用此命令安装内核并重启！

安装内核时，请注意区别：

Debian的

下载内核安装包至/ home / tcp_nanqinlang，脚本第二项运行完成后移除该文件夹

系统中只会留下新安装的内核，原有的所有内核都会被移除

对于亲版本，安装的内核版本由你指定，若不确定应输入哪个版本号，直接回车即可，会安装v4.10.10版本内核

指定安装内核版本为v4.13.x时，会使用新版本内核适配的源码

本魔改项目暂不支持v4.14及以上版本内核

此命令执行完毕后，请根据脚本内提示确认内核是否已安装完毕

CentOS：套路和上面Debian的大致相当，主要在于以下区别：

不会询问安装版本号，直接安装内核版本v4.12.10

内核安装完成后，中系统-会装有linux-ml-4.12.10 linux-ml-devel-4.12.10 linux-ml-headers-4.12.10三个内核

内核安装完成后，系统中依旧会留有旧版本的linux-x.xx.xx-ml内核，这些残留的内核，会在执行第二个选项“安装并启用算法”后被移除

确认内核更换完成后，重启你的 vps。

重启开机后，再次运行该脚本，选择第二项: 安装并开启算法。

开启算法
用于编译并启用魔改BBR算法。

检查运行状态
用于检查tcp_nanqinlang是否已被加载（已安装）和启用（正在运行）。

卸载
不会删除已安装的内核，仅移除sysctl.conf中的相关设置项。然后重启机器后，魔改BBR才会停止运作。

注意事项
一定要在执行完成安装内核并重启vps后，才能执行安装并启用算法
卸载命令不会改动内核
若个版本的编译过程报错，请留言
手动教程
以下是Debian或CentOS的手动安装的教程：

https://github.com/tcp-nanqinlang/wiki/wiki/manual-debian
https://github.com/tcp-nanqinlang/wiki/wiki/manual-centos
相关问题
https://github.com/sometimesnaiveorg/mainland/issues/6