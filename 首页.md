各插件配置文件的编写方法请参考相应页面

参数： `screen` / `tmux`

与使用的后台会话程序一致即可，必须作为第一个参数

配置文件： `updater.conf`
## 配置文件
| 参数         | 填写内容                                                     |
| ------------ | ------------------------------------------------------------ |
| STEAMCMD_BIN | steamcmd执行文件的路径，从软件源安装则填`steamcmd`即可       |
| LOGIN        | steamcmd的登录设置，一般为`anonymous`匿名登录，必要时填`用户名 密码`（推荐为服务端注册单独账号） |

## 配置文件范例
steamcmd为手工安装在`~/steamcmd`下，更新的服务端不要求用户登录；
<pre>
STEAMCMD_BIN=~/steamcmd/steamcmd.sh
LOGIN=anonymous
</pre>