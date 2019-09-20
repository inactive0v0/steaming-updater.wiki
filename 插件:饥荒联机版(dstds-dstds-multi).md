# 单服务端插件(Deprecated)
一台云服运行单个服务端时可用

参数： `dstds`

配置文件： `plugins/dstds.conf`

## 配置文件
| 参数项       | 说明                                                         |
| ------------ | ------------------------------------------------------------ |
| START_SCRIPT | 服务端启动脚本                                               |
| INSTALL_DIR  | 服务端安装目录，同steamcmd的`force_install_dir`参数，默认安装路径时允许留空 |
| SESSION      | screen或tmux的会话名，可用screen -ls或tmux 查看，只有一个会话时允许留空，但不推荐 |
| WINDOW       | screen或tmux中会话的窗口ID，未增加窗口时取0即可，允许留空，但不推荐 |
| CLUSTER      | 饥荒服务端的Cluster参数，参照下方的路径填写即可              |
| SHARD        | 饥荒服务端的Shard参数，参照下方的路径填写即可                |
| SERVER_LOG   | "$HOME/.klei/DoNotStarveTogether/$CLUSTER/$SHARD/server_log.txt"<br />无需修改 |


## 配置文件范例

<pre>
START_SCRIPT=~/Master.sh
INSTALL_DIR=~/dontstarvetogether_dedicated_server
SESSION=Master
WINDOW=0
CLUSTER=MyDediServer
SHARD=Master
SERVER_LOG="$HOME/.klei/DoNotStarveTogether/$CLUSTER/$SHARD/server_log.txt" 
</pre>

# 多服务端插件
一台云服运行一个或多个服务端时可用

参数： `dstds-multi`

配置文件： `plugins/dstds-multi.conf`
`plugins/dstds-multi.*.conf` 符合格式的文件都会被读取

