# Go 语言通用

这个预设设计用于运行任何通用的 Go 应用，允许用户从 GitHub 仓库中提取自己的 Go 源代码。

启动配置和命令可能需要修改才能正常工作。

用户无法上传自己的代码，因为这是为构建最终机器人而构建的。

`GO_PACKAGE` 是 Go 仓库的变量，即 `github.com/aurieh/ddg-ng`
`EXECUTABLE` 是构建的可执行文件变量，即 `ddg-ng`

## 配置

服务器将卡在 `starting` 状态，直到修改预设启动配置。你必须编辑文本，使其匹配机器人在Pterodactyl面板上打印的内容，以便检测到它正在运行。
![image](https://user-images.githubusercontent.com/10975908/126516861-c5cb4630-9f25-405c-8199-97bf5ec15a7f.png)

当不同机器人被使用时，你可以使用数组设置多个不同值

```json
{
  "done":[
    "change this text 1",
    "change this text 2"
  ]
}
