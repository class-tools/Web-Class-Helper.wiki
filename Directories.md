### 资源文件

`resources` 文件夹下的所有子文件夹及其下的文件。

`help` 子文件夹下用于存放程序运行时 `help [command]` 命令所需的资源文件。

`website` 子文件夹下用于存放程序运行时可能需要跳转到网页的快捷方式。

### 运行时生成

`settings.json` 是初次运行程序的配置文件。

`data` 文件夹下最终会有 7 个 Json 格式的 `.json` 数据文件，分别保存着星期一到星期日的闹钟提醒存档，请勿随意更改。

`logs` 文件夹下用于存放 `.log` 日志文件，保存着每一次程序运行的详细信息，您在报告错误时可以向我们发送该次运行日志文件。

### 目录结构

```
Web-Class-Helper
- settings.json
- resources/
- - help/
- - - anti-idle.dat
- - - clock.dat
- - - .
- - - .
- - - .
- - website/
- - - releases.url
- - - wiki.url
- - - .
- - - .
- - - .
- data/
- - clock.json
- - task.json
- - work.json
- - Sunday.json
- - Monday.json
- - .
- - .
- - .
- logs/
- - 20220101000000.log
- - .
- - .
- - .
```