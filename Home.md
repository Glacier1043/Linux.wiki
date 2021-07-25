Welcome to the Linux wiki!

推荐方案

工具：V2ray+proxychains

实测环境：Manjaro

V2ray的安装：

V2ray图形界面软件为Qv2ray

软件建议存至 /opt/v2ray ,因为opt中通常安装来自第三方的软件

第一步：访问`https://github.com/v2ray/v2ray-core/releases` ，根据所使用的系统下载并解压相应的v2ray-core

（此时我所使用的为： v2ray-linux-64.zip ）

第二步：访问`https://github.com/Qv2ray/Qv2ray/releases` ，根据所使用的系统下载并解压相应的Qv2ray

（此时我所使用的为： Qv2ray.v2.7.0-pre2.linux-x64.AppImage

第三步：执行命令`chmod +x Qv2ray.v2.7.0-pre2.linux-x64.AppImage`，为其赋予执行权限

第四步：执行命令`./Qv2ray.v2.7.0-pre2.linux-x64.AppImage`运行软件，看到如下图所示的界面


点击首选项（Perferences）打开配置菜单

点击内核设置，配置v2ray执行文件的路径（core Excutable Path）以及v2ray所在目录（v2ray Assets Directory）

配置完后点击，检查v2ray核心配置（Cheak V2ray Core Settings），看是否报错，没报错则配置正确，点击右下角OK回到主界面。

接着点击左上角分组，进入界面如下：

若刚使用，组列表一个只有一个默认的

点击订阅设置，勾选此分组是一个订阅，填写一些网站上得到的订阅链接，最后更新订阅，更新成功后可以点击左上角的连接，看到节点列表。

出现节点列表后，则可以点击右下角OK，回到主界面。

双击左边出现的组即可看到节点列表，右键节点即可选择连接。

proxychains的安装:

`yay -S proxychains-ng`

安装之后，用vi或其他文本编辑器打开`/etc/proxychains.conf` ,文本最后一行修改（如存在要添加的文本的类似形式）或者添加如下一行

`socks5 127.0.0.1 1089`

端口号根据所使用的软件的socks默认端口或者个人定义修改

使用指令形如：

`proxychains curl https://www.google.com`

即proxychains后面加上指令。

同样的，配置浏览器（firefox）的网络便可使其得到代理效果。

 

未经本人测试过的：

进一步的配置：

不想输入proxychains？

去 `/etc/environment` 中加上两个环境变量

`http_proxy="http:127.0.0.1:8889"`
`https_proxy="http:127.0.0.1:8889"`

或者

`export http_proxy="socks://127.0.0.1:1089"`

`export https_proxy="socks://127.0.0.1:1089"`

或者

`export all_proxy="socks://127.0.0.1:1089"`

端口号看自己情况改，然后重启系统，并确保v2ray连上了节点。

某些情况下可能会用到的：

使终端得到代理：

在终端中输入如下，或者把这两条命令写入终端的配置文件（好处是，这样就是永久的）

```
export http_proxy="http://127.0.0.1:8889"
export https_proxy="http://127.0.0.1:8889"
```

走socks5协议的话：

```
export http_proxy="socks5://127.0.0.1:1089"
export https_proxy="socks5://127.0.0.1:1089"
```

或者直接设置ALL_PROXY

`export ALL_PROXY=socks5:127.0.0.1:1089`

最后应用配置

`souce ~/.bashrc`

 
 