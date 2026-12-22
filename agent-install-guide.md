# 让 Agent 安装 evatick

将下方请求发给准备使用插件的 Codex 或 Claude Code。也可以自己按下面的步骤操作。

> 请阅读 https://raw.githubusercontent.com/xiaochaohit/evatick-plugins/main/agent-install-guide.md ，为当前客户端安装 evatick。先检查已有安装，只添加缺少的部分。告诉我安装的版本和下一步怎么授权。登录和权限由我在浏览器中处理，不要访问我的研究库。

## 1. 核对客户端和插件来源

只在用户要求安装的那一个客户端里操作。先确认终端与用户的 Agent 使用同一台设备和同一配置。若无法确认、没有终端权限，或对应命令不可用，给用户列出适用的手动步骤，停在这里。

- **Codex** 用 `codex plugin marketplace list` 和 `codex plugin list` 查看来源与安装状态。
- **Claude Code** 用 `claude plugin marketplace list` 和 `claude plugin list` 查看来源与安装状态。

预期来源是 [xiaochaohit/evatick-plugins](https://github.com/xiaochaohit/evatick-plugins)，市场和插件都叫 `evatick`。若同名市场来自其他仓库或本地目录，先说明差异，让用户决定是否切换，保留原来的设置。如果用户已经禁用插件，先确认是否要重新启用。

## 2. 只执行缺少的步骤

第一行添加市场，第二行安装插件。已有同源市场时跳过第一行，已安装并启用时直接检查结果。不要安装其他软件、添加额外的 MCP 服务或更改 Git 全局设置。

### Codex

```sh
codex plugin marketplace add xiaochaohit/evatick-plugins
codex plugin add evatick@evatick
```

用 `codex plugin list --marketplace evatick` 确认插件已安装并启用。桌面端也可以在「插件」里添加市场，来源填 `xiaochaohit/evatick-plugins`，保留默认分支，稀疏路径留空，选中该市场下的 evatick 并安装。

### Claude Code

```sh
claude plugin marketplace add xiaochaohit/evatick-plugins
claude plugin install evatick@evatick
```

用 `claude plugin list` 确认 `evatick@evatick` 的版本和启用状态。在 Claude Code 对话中也可以依次输入 `/plugin marketplace add xiaochaohit/evatick-plugins` 和 `/plugin install evatick@evatick`。

## 3. 告知用户怎样授权

向用户报告客户端、市场来源、插件版本和启用状态。如果安装失败，指出失败步骤和下一步检查方法。安装完成后请用户按提示重启客户端或新开会话。授权需要用户亲自完成，仅给出当前客户端适用的命令。

- **Codex** 在终端运行 `codex mcp login evatick`。
- **Claude Code** 在终端运行 `claude mcp login plugin:evatick:evatick`，也可在会话中输入 `/mcp` 并选择 evatick 连接。

请用户在浏览器核对账号和客户端，首次建议选择「允许只读」。不要代选权限、索取凭据、读取授权回调或访问个人研究数据。安装成功与账号连接成功要分开说明。

## 4. 由用户在新对话中验证

> 请用 evatick 只读检查当前账号、权限和可用行情日期。账号脱敏显示，先别读取我的因子和策略。

返回的账号与权限符合预期后，按[第一次对话](https://wiki.evatick.com/usage/)校验一个草稿。遇到连接问题，请看[授权和排查](https://wiki.evatick.com/plugin/)。
