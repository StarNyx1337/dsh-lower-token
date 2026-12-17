# dsh-lower-token

一个省 token 的 DSH 插件，为 DSH 添加 **DaFeiYu** Agent 预设。

- 插件包名：`dsh-lower-token`
- 作者：StarNyx1337
- 预设 ID：`df-helper`
- 预设名称：`DaFeiYu`
- 预设描述：聊天写代码，帮主人执行指令，少吃点 token

## 安装

将仓库克隆到 DSH 工作目录，然后用 `plugin_manager` 的 `install_bundle` 安装该目录：

```bash
git clone https://github.com/StarNyx1337/dsh-lower-token.git
```

安装后，在 DSH 的 Agent 预设列表中选择 **DaFeiYu**。

## 文件

- `package.json`：插件包信息和图标配置
- `cordis.patch.yml`：注册 `df-helper` 预设及其工具、技能和插件
- `icon.jpg`：插件图标
- `locale/en.json`、`locale/zh.json`：插件标题和描述
