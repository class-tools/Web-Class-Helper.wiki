**此页面适合开发人员 / 贡献者阅读。**

**本项目使用的开发环境为 Windows 11 Professional & MSVC C++ Standard Latest & Python 3.10，供参考。**

**以下部分内容可能会使用 C++ 20 非标准库及 Python 3.10 第三方库。**

_由于 Python 3.9 及以上不再支持 Windows 7 及以下的操作系统，故本项目同理。_

### 命令主要算法逻辑

**此处仅列举较容易产生错误的命令。**

`clock` 主命令下的所有子命令的操作均由 C++ 标准 STL 容器 `multimap <int, pair <int, string>>` 实现。

说明 / 提示：仅允许修改非键值的 `mulitmap.second.second` （`string`）。

#

`task` 及 `work` 主命令下的所有子命令的操作均由 C++ 标准 STL 容器 `set <string>` 实现。

#

`ow` 通过把随机句子 API 提供的字符串通过 `urlmon.dll` 中 `URLDownloadToFileA` 下载临时文件到本地读取后对源字符串进行 `UTF8ToANSI()` 转码后输出。

#

`hide` 及 `Ctrl + Down` 快捷键通过程序初始化时 `GetForegroundWindow()` 获取的控制台窗口句柄使用 `ShowWindow()` 进行操作。

#

`time` 通过 `WCH_GetTime()` （**本项目特有**） 返回的结构体获取所需信息。

#

`pi` 通过按键事件函数 `keybd_event()` 模拟按下 `Print Screen` 并使用 `system()` 运行外部 Python 经编译二进制文件。

#

`anti-idle` 启用时使用 `ShowWindow()` 对获取了窗口名称为 `Shell_trayWnd` 的任务栏句柄进行操作，挂起单独进程隔 15 秒一次遍历 `task` 列表对每个元素进行 `TerminateProcess()` 终止进程操作。

#

`update` 使用与 `ow` 同理的方法从团队官网获取最新版本号并与当前程序版本号进行比较，同时启用 `WCH_ProcessBar()` 子线程，若需更新则通过 `system()` 使用默认浏览器打开最新 GitHub Release 页面。

### 项目特有主要函数

`WCH_GetTime()` 通过对源 `time()` 返回的结构体进行特殊处理最终得到准确当前区域的系统时间。

#

`WCH_ProcessBar()` 一般在子线程中使用，用于重复调用 `WCH_PrintProcessBar()` 在终端不断输出活动的进度条（实现方法为模仿 Backspace `\b` 删除字符并重新输出新的进度条）。

#

`WCH_spilt()` 用于对在命令提示符后输入的字符串进行分割，返回 `vector <string>`，以便各命令对输入命令进行判断和读取（同时也有效的规避了部分直接使用 `cin` 造成的许多非期望的行为）。

### 外部 Python 经编译二进制文件

`img.exe` 把剪贴板内容中的图片保存到用户的 “图片” 文件夹中（通过对注册表进行访问以获取用户名）。

#

`speedtest.exe` 创建 Python Tkinter GUI 窗口并添加监听当前网络下行数据量的 `label`（隔 1 秒刷新一次）。

#

`trans.exe` 通过获取 C++ 主程序调用此程序时的命令行参数并使用 **有道翻译 API** 上传数据后获取 JSON 格式字符串并提取结果。