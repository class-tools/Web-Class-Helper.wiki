Q: 为什么 `ow`, `trans`, `update`, `anti-idle`, `fate` 等命令无任何输出？

A: 可能是由于是程序的权限不足以在安装目录创建临时文件，可通过修改权限设置修复（建议设置 `Everyone` 为 `完全控制`）。

Q: 为什么 `update` 命令总是获取最新版本号失败？

A: 可能是因为您的计算机访问 GitHub Pages 服务器不稳定，请稍后再试。

Q: 为什么 `help` 命令会显示 `File processing failed`？

A: 可能是由于程序的权限不足以在安装目录的 `resources/help/` 目录读取文件 / 资源文件缺失，可通过修改目录权限设置（设置建议如上） / 重新安装程序解决。

#

若您对计算机软件开发有一定的经验，可以参见 [开发人员手册](./Notices) 对相关片段进行分析并提供给我们相关的意见，以更加方便的让我们尽快修复 / 增减。

若有疑问欢迎发送邮件至 [ldfx_ryc@163.com](mailto:ldfx_ryc@163.com) 寻求技术人员的支持或者在本项目发布新的 [Issue](https://github.com/class-tools/Web-Class-Helper/issues)。