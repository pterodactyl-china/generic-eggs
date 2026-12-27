# Nodemon （JavaScript 和 TypeScript）

厌倦了手动重启机器人？Nodemon 会自己做到。

Nodemon 是一个工具，通过检测到目录中文件发生更改时自动重启 Node 应用程序，帮助开发基于 Node.js 的应用程序。Nodemon 不需要对您的代码或开发方法进行任何额外更改。

此预设设计用于运行任何通用 JavaScript 应用程序，允许用户从 GitHub 仓库中提取自己的 JavaScript 或 TypeScript 源代码。

有一个选项允许用户上传自己的文件来运行机器人。

启动配置和命令可能需要修改才能正常工作。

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
