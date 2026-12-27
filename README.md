# UEQuickStart

[Read about UEQuickStart in English on mzsh.me](https://mzsh.me/g/en/works/ue-quick-start/)

[在 mzsh.me 查看 UEQuickStart 的介绍](https://mzsh.me/g/works/ue-quick-start/)

一键编译并启动 Unreal Engine 项目的 GUI 工具，让非程序人员也能自己编译项目。

## 解决什么问题

- 美术/策划修改资源后需要编译，但不想麻烦程序同学
- 不想等待 Binaries 上传同步

## 使用前提

机器上已成功运行过一次项目（环境已配置好）

## 核心功能

- 双击即用，自动检测项目和引擎
- 编译前自动修复跨平台换行符问题（LF/CR → CRLF）
- 实时显示编译日志
- 编译成功后一键启动项目
- 后台编译支持 `--test --engine 5.8`，指定本次引擎版本，不修改工程关联

## 文档

详细使用说明见 [Docs/README.md](Docs/README.md)
