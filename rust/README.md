# Rust 语言通用

此预设设计用于运行任何通用的 Rust 应用程序，使用 Cargo 让用户能够从 GitHub 仓库中提取自己的 Rust 源代码。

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
