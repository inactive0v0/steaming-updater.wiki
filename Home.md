[中文版本](https://github.com/inactive-virus/steaming-updater/wiki/%E9%A6%96%E9%A1%B5) 

For how to edit the plugins' configuration files, please refer to their corresponding wiki pages.

Positional argument value: `screen` / `tmux`

Should match the window manager used for the server's backend shell. Should be the first argument.

Configuration file: `updater.conf`
## Options
| Option       | Value                                                        |
| ------------ | ------------------------------------------------------------ |
| STEAMCMD_BIN | Path of the `steamcmd` executable. if it was installed via package manager, `steamcmd` should be sufficient. |
| LOGIN        | Login credentials for SteamCMD. Usually `anonymous` for anonymous login; `<Username> <Password>` when credentials are necessary. (A dedicated account for this purpose is recommended.) |

## Configuration file example
In this example, SteamCMD is manually installed under `~/steamcmd`, and the server to be updated does not require login.
<pre>
STEAMCMD_BIN=~/steamcmd/steamcmd.sh
LOGIN=anonymous
</pre>