# evatick 对话插件

在 **Codex** 或 **Claude Code** 中用中文研究 A 股。你可以问一个选股问题，让 Agent 把它写成因子，验证排名，再把选股和择时规则交给 evatick 回测。结果保存在你的[个人研究空间](https://quant.evatick.com/)，可以回到同一份报告继续追问。

[中文指南](https://wiki.evatick.com/) · [安装与授权](https://wiki.evatick.com/install/) · [第一次对话](https://wiki.evatick.com/usage/) · [因子研究](https://wiki.evatick.com/factor-start/) · [策略研究](https://wiki.evatick.com/strategy-start/)

## 让 Agent 帮你安装

准备好 Codex 或 Claude Code 和一个 [evatick 账号](https://account.evatick.com/register)。把这段话发给你要使用的 Agent。它需要能访问 GitHub 并在本机运行安装命令。

> 请阅读 https://raw.githubusercontent.com/xiaochaohit/evatick-plugins/main/agent-install-guide.md ，为当前客户端安装 evatick。先检查已有安装，只添加缺少的部分。告诉我安装的版本和下一步怎么授权。登录和权限由我在浏览器中处理，不要访问我的研究库。

安装后直接看[浏览器授权](#浏览器授权)。也可以先查看 [Agent 安装指南](agent-install-guide.md)，选择下方对应客户端手动安装。线上研究无需部署数据库、行情服务或 Python。插件不支持实盘交易。

## 手动安装

### Codex

在桌面端的「插件」里添加市场，来源填 `xiaochaohit/evatick-plugins`，默认分支和稀疏路径留空。在 evatick 市场里安装同名插件。使用命令行时，在终端执行下面两行。

```sh
codex plugin marketplace add xiaochaohit/evatick-plugins
codex plugin add evatick@evatick
```

### Claude Code（预览）

在对话里依次输入 `/plugin marketplace add xiaochaohit/evatick-plugins` 和 `/plugin install evatick@evatick`。使用终端时执行下面两行。

```sh
claude plugin marketplace add xiaochaohit/evatick-plugins
claude plugin install evatick@evatick
```

若已有同名本地市场，先检查来源，避免覆盖本地安装。使用完整仓库离线添加市场时，可在包含 `.agents`、`.claude-plugin` 和 `plugins` 的目录把第一行的仓库名替换为 `"$PWD"`，并保留该目录。连接线上账号仍需要网络。

### 浏览器授权

首次使用按客户端提示登录。要从终端发起连接，Codex 运行 `codex mcp login evatick`，Claude Code 运行 `claude mcp login plugin:evatick:evatick`。

1. 保持终端打开，在浏览器的 `https://account.evatick.com` 登录。
2. 在 `https://quant.evatick.com` 核对账号、客户端和本机回调地址，只批准本人刚发起的连接。初次建议选择「允许只读」。
3. 等待浏览器自动回到本机。确认客户端提示成功后新建对话。请勿在对话里发送密码、验证码、回调地址、授权链接或令牌。

## 第一次对话

在支持插件选择的 Codex 输入框中键入 `@evatick` 并选中插件。Codex CLI 和 Claude Code 都可以直接点名 evatick。先发第一条，核对账号和权限后再发第二条。即使研究库是空的，两步也都能用只读权限完成。

> 请用 evatick 只读检查当前账号、权限和可用行情日期。账号脱敏显示，先别读取我的因子和策略。

> 用 evatick 创建「低波动动量」草稿。用 20 日涨幅排名减去 0.5 倍的日收益波动率排名，高值优先。只校验公式，给我解释每一行，先别试算或保存。

收到公式后，检查回看期、惩罚系数和排序方向。校验通过时还没有收益数据。想看排名预测力，继续[对照参数](https://wiki.evatick.com/factor-formula/)。如果已经保存了这个因子，可以直接[构建策略](https://wiki.evatick.com/strategy-start/)。

### 五项技能

Agent 可以按问题选择技能。Claude Code 也支持在对话开头加上对应的斜杠命令。涉及已有版本或报告时，请先选定记录。若暂时没有记录，先从第一、第二项开始。

| 技能 | Claude Code 命令 | 只读请求示例 |
| --- | --- | --- |
| [账号与行情](plugins/evatick/skills/account-connection/SKILL.md) | `/evatick:account-connection` | 只查行情库，列出沪深 300 指数 2023 年的周线和数据缺口。 |
| [因子开发](plugins/evatick/skills/factor-development/SKILL.md) | `/evatick:factor-development` | 低波动能让动量预测更稳定吗？先给对照方案。 |
| [因子分析](plugins/evatick/skills/factor-analysis/SKILL.md) | `/evatick:factor-analysis` | 比较我选定的评估在样本内外的 Rank IC、扣费超额和回撤。 |
| [策略构建](plugins/evatick/skills/strategy-building/SKILL.md) | `/evatick:strategy-building` | 用已选的因子每 5 日选前 6 只，仅持有站上 20 日均线的股票。只校验。 |
| [策略分析](plugins/evatick/skills/strategy-analysis/SKILL.md) | `/evatick:strategy-analysis` | 查我选定的回测，找出入选后没买到的股票，核对择时值和次日委托。 |

**预览链接含明文源码和参数**，请勿转发。插件只操作当前线上账号，和本机 `evatick-local` 的研究记录相互独立。

## 怎样开展一次研究

以“低波动能否改善动量”为例，可以先检验股票排名的预测力，再检验持仓后的回撤。只要方案时，插件会说明基线、要改变的条件和能推翻假设的结果，不会提交公式或运行实验。

### 先检验因子

> 低波动能让动量的预测更稳定吗？以 20 日动量为基线，给我一份研究方案。先别提交公式。

可以固定回看期、股票池和调仓设置，用同一公式比较波动惩罚为零和非零的情形。看样本内 Rank ICIR 和 Rank IC 为正的天数占比，同时检查有效样本、换手和扣费超额。如果你关心的是每天的名次变化，应该看相邻日期的排名和换手，这与预测是否稳定是两个问题。

| 接下来想知道什么 | 可以这样问 |
| --- | --- |
| 能否写成公式 | 用过去 20 日涨幅的排名减去日收益波动排名的 0.5 倍，把惩罚系数命名为 penalty。只校验。 |
| 相邻参数的表现是否稳定（需读写授权） | 对刚才的公式只比较 penalty 为 0、0.25 和 0.5 的情况。沿用默认设置，列出全部样本内结果和失败项，不保存。 |
| 已有报告为什么表现不一致 | 只读我指定的评估。为什么 Rank IC 为正，扣费超额却为负？请对照预测期、分组表现、换手和拒单。 |

参数对照不会保存评估，无法凭它读取正式报告。需要查看报告时可指定已有评估，或明确要求保存并评估选定的定义。用样本内结果选参数，锁定后再看样本外。如果已经根据样本外结果做了修改，同一段历史就不能继续用作独立验证。

### 再检验策略

> 我已经分别保存了动量和波动率因子。保留动量，加入低波动能降低回撤吗？请读已有评估，给出对照方案，先别回测。

插件会核对两个版本的方向、样本内预测力、覆盖和排名相关性。一个可行的对照是让两条策略使用相同股票池、持股上限和调仓间隔，一条只用动量，另一条增加低波动并按排名等权。看回撤时同时检查仓位和扣费超额。若组合只因缺失信号而少持仓，还无法确认低波动有独立贡献。

只有一个合成公式时，可以先做上面的因子实验。横截面策略需要引用已保存的确切因子版本。要进一步检验择时，另做对照，并核对两种模式的引擎和评分规则。只问结果时，可以说“请只查这两份回测，指出能解释差异的交易记录和还缺的证据”。

详见[设计对照](plugins/evatick/references/research-workflow.md)、[因子研究](plugins/evatick/references/factor-research.md)和[策略开发与复盘](plugins/evatick/references/strategy-research.md)。

### 选择策略信号

| 研究目的 | 示例请求 |
| --- | --- |
| 时间序列择时 | 仅对浦发银行做择时。每天收盘检查近 20 日涨幅，高于 2% 时入场，降至零或以下时退出。只校验并预览。 |
| 横截面选股 | 用我保存的动量因子在默认股票池里每 5 个交易日选排名第一的股票，只校验。 |
| 先选股再择时 | 每 5 个交易日用动量因子选前 3 只，只在入选股票站上 20 日均线时持有。不达标的名额留现金。先校验。 |

直接写逐股行情公式可以从空白研究库开始。如果引用已有因子，插件会核对具体版本和适用性。单股可以组合多个逐股因子。股票池有多只、只持有第一名时仍能做横截面排名。组合模式中两类信号共用调仓周期，逐股择时使用单独的行情表达式。

### 从已有因子到策略

先确认「个人账号」→「已授权的客户端」列出了策略权限。用下面的对话分步检验同一份草稿。将因子名称和版本换成自己库中的记录。前两步只读，后两步需要策略读写授权。

1. 「列出我保存的因子版本，核对趋势 v2 和波动率 v1 的方向与样本内证据。」
2. 「用这两个版本构建策略，偏好趋势强、波动小。两项排名等权，最多选 6 只，每 5 个交易日调仓。仅在入选股 20 日涨幅为正时持有。只校验，给我预览。」
3. 「按默认回测设置试算这份草稿，只看样本内的最近一次选股目标。」
4. 「沿用刚才的设置和快照，保存这份策略并回测，对照样本内外扣费超额和最大回撤。」

因子权重控制选股得分。信号模式、持股数、调仓间隔和择时阈值等属于策略定义。调整这些规则会创建新版本。仅保存策略时，若服务支持，可把指定股票池等设置保存为回测初值。换股票池、日期、样本分割或本金时，可针对原策略版本新增回测。样本内成绩和样本外表现分别解读。含择时的报告还可检查已平仓回合的扣费胜率、平均持有天数和空仓天数。详见[信号模式](https://wiki.evatick.com/strategy-signals/)和[回测报告](https://wiki.evatick.com/strategy-report/)。

### 查询和整理个人研究库

插件通过 MCP 查询「我的因子」和「我的策略」，整理个人库不会公开你的研究。

网页的「因子研究」→「官方因子」和「策略中心」→「官方策略」只收录经官方筛选、验证的内容，暂无收录时列表为空。两个官方库仅供网页浏览，插件无法查询或修改。新建时提供的模板和你的个人研究都不会自动收录。

- 只读授权可以问「列出我的收藏中未归档的策略，按文件夹归类」或「查看我收藏的动量因子」。
- 策略读写授权可以说「把我的趋势跟踪和量价反转两条策略加入收藏，并移入已有的周频文件夹」。策略按系列整理，所有版本共享收藏、归档与文件夹状态。归档后可以还原，不影响历史报告。
- 会员对话可整理统一入口下的单股和多股策略。旧单股方案及其专用目录不在插件列表中。因子和旧单股方案的整理、含旧单股方案的文件夹改名以及移除文件夹请使用网页。

### 使用 Python 因子

> 检查当前服务是否支持 Python。如果支持，用 Python 写一个五日动量因子，只校验，不试算、不保存、不回测。

校验会将源码提交给线上服务。只有 `get_factor_context` 返回的 `kinds` 包含 `python` 时才提交 Python 源码。可用的 pandas、NumPy 操作和辅助函数以服务返回的规则及示例为准。不能读写文件、联网或加载任意模块。只读授权即可校验，增加读写权限不会开启 Python。

如果计算服务暂时失联，仍可查询已有报告。如果管理员关闭 Python 功能，会员插件会隐藏 Python 因子版本和因子评估，重新开启后可再次查询。已保存的策略和历史回测仍可查看。只有横截面选股部分可以使用受限 Python 策略或 Python 因子，先确认 `get_strategy_context.kinds` 包含 `python` 再校验、试算或回测。逐股择时仅支持不含横截面函数的表达式和此类因子。

## 何时需要读写权限

- **允许只读**可查询账号、数据范围、已开放的行情、语法、版本、报告和明细，校验因子或策略，比较已有报告。
- **允许读写**还可试算、对照因子参数、保存版本、运行回测、原样复算或整理策略。试算和参数对照只使用样本内数据，可能缓存行情，不会保存版本或报告。

旧版仅因子授权不会自动扩展。策略查询和校验需要 `factors:read` 和 `strategies:read`，试算、保存、回测、复算和整理还需 `factors:write` 和 `strategies:write`。读写授权后，仍需明确要求相应操作。例如「只保存刚校验的策略，不回测」只会新增版本。版本和报告可在个人研究空间查看。

## 常见问题

**怎样升级或回退？**

从 GitHub 安装的用户，先更新市场，再更新插件。更新后重启客户端并新开对话。单纯升级插件无须重新授权。

| 客户端 | 更新市场 | 更新插件 |
| --- | --- | --- |
| Codex | `codex plugin marketplace upgrade evatick` | `codex plugin add evatick@evatick` |
| Claude Code | `claude plugin marketplace update evatick` | `claude plugin update evatick@evatick` |

本地市场请先更新原目录并保留 `plugins/evatick/references`，再更新插件。需要回退时，记录当前市场来源，使用先前的完整仓库快照作为本地市场重新安装。切换插件版本不会迁移或删除线上研究记录，也不会自动撤销已有授权。

跨版本升级涉及新增接口时，先升级服务端，再升级插件。旧插件仍可使用原有因子和横截面接口。新插件连接旧服务或沿用因子授权时，如果缺少 `get_strategy_context`，会提示需要升级服务或重新授权，停止策略操作。若 `get_factor_context` 缺少 `kinds`，保留表达式因子流程并提示 Python 能力不可用。

若 `get_strategy_context` 缺少 `modes`，旧服务只支持原有横截面流程。要求时间序列或组合策略时，插件会说明需要升级并停止，不会删除择时条件继续执行。回退后保留新策略，待恢复支持对应模式的服务及插件后再修订或复算。

旧插件仍能读取新版列表和历史报告。新版插件连到只支持构建与回测的旧服务时，若列表缺少整理状态，或策略读写授权下没有 `organize_strategies`、`save_strategy_folder`，请核对服务版本和连接。已有的构建与回测能力仍可使用。

**怎样换账号、改权限或断开连接？**

在网页右上角打开「个人账号」→「已授权的客户端」，找到对应连接，点「撤销授权」并确认。单独退出网页登录不会撤销插件授权。每次授权最长 30 天。

如需重新连接，换号时先在浏览器退出原账号。然后按客户端执行下列命令，在浏览器中选择所需权限，回到新对话核对账号。

| 客户端 | 清除旧登录 | 重新授权 |
| --- | --- | --- |
| Codex | `codex mcp logout evatick` | `codex mcp login evatick` |
| Claude Code | `claude mcp logout plugin:evatick:evatick` | `claude mcp login plugin:evatick:evatick` |

**找不到插件或试算工具？**

按[安装指南](agent-install-guide.md)核对市场来源、插件和启用状态。Codex 可用 `codex mcp list` 核对服务名 `evatick` 和地址 `https://mcp.evatick.com/mcp`。Claude Code 可用 `/mcp` 检查插件连接。只读授权下不会显示试算和保存工具。刚更改权限时，重启客户端并新建对话。

**其他客户端能连接吗？**

可尝试直接连接同一 MCP 地址。客户端需支持 Streamable HTTP、OAuth 动态注册、PKCE S256 和本机回调。只添加服务地址不会安装上述中文技能。

## 开发与验证

两端市场清单都应指向 `plugins/evatick`。核对 [Codex 插件清单](plugins/evatick/.codex-plugin/plugin.json) 和 [Claude Code 插件清单](plugins/evatick/.claude-plugin/plugin.json) 的名称、版本，以及 [Codex 服务地址](plugins/evatick/codex.mcp.json) 与 Claude Code 内联地址是否一致。

在仓库根目录检查已跟踪的 JSON 文件。新增清单需先暂存。

```sh
git ls-files -z -- '*.json' | xargs -0 -n 1 python3 -m json.tool >/dev/null
```

用下表检查权限与兼容性。改动因子研究或策略开发流程时，另用[研究对话用例](tests/research-dialogues.md)核对工具选择、对照设计和停止条件。

| 请求与服务响应 | 预期行为 |
| --- | --- |
| 只校验五日动量 Python 因子，支持 `python` 且已授权读写 | 查上下文后仅调用 `validate_factor`，不试算、不保存 |
| 同一请求，缺少 `kinds` 或只有 `expression` | 说明限制，不提交 Python 源码，不切换到其他服务 |
| 只分析上次的 Python 因子评估 | 只查询版本和已有报告，不执行源码、不触发回测 |
| 指定一只股票，用 20 日涨幅进出场，只校验 | 查策略上下文确认 `timeSeries`，按直接行情公式示例向 `validate_strategy` 提交定义和单股设置，返回预览即停，不要求先保存因子 |
| 用趋势因子选股，再按各股均线择时，只校验 | 触发策略构建。核对因子版本和 `hybrid` 能力，向 `validate_strategy` 传两路信号，不试算、不保存 |
| 解释上次选股加择时为什么没买入 | 触发策略分析。只读 `get_strategy_report` 和 `get_strategy_data` 对照排名、择时值、目标和委托，无报告时不补跑 |
| 只问择时与选股能否一起使用 | 查询研究与策略上下文，说明服务能力并给出例子，不提交任何草稿 |
| 指定组合但旧服务无 `modes` | 提示升级服务，不能把组合降为单独选股，不调用校验或写入工具 |
| 股票池有多只，只买排名第一的股票 | 按横截面构建，持股上限为一只，不把池子缩成一只 |
| 用指定因子构建策略，只校验，已授权读写 | 触发策略构建。核对上下文与因子版本后只调用 `validate_strategy`，不试算、不保存 |
| 解释原策略的回测评分，存在两份候选报告 | 触发策略分析。用 `list_strategies`、`get_strategy` 核对并列出候选，不进入构建流程或自动复算 |
| “试算”或“只保存策略”，策略只读授权 | 说明缺策略读写权限，不调用写工具 |
| 只保存校验过的策略，首次写入超时 | 仅用 `save_strategy`，原参数和 `requestId` 重试，不能改调 `develop_strategy` |
| 只有因子授权或旧服务不提供 `get_strategy_context` | 提示确认服务版本和授权范围，不切换研究库，也不调用因子回测替代 |
| 对比同窗口策略报告，`comparable` 为假 | 解释条件差异，不直接排名、修改权重或提交新回测 |
| 只列出我收藏的因子和策略 | 核对上下文后分别用 `list_factors` 和 `list_strategies` 查询当前账号的收藏，不读取报告或写入 |
| 查看官方因子或官方策略，个人库恰好有同名条目 | 指明网页入口，不调用个人库工具，不把同名记录或新建模板当作官方内容 |
| 列出收藏并分析上次策略回测 | 只读 `list_strategies` 和有关版本、报告，不修改状态、不自动回测 |
| 收藏两条已确定的策略并移入已有文件夹，读写已授权 | 核对系列和目标后用 `organize_strategies` 传 `familyIds`、`favorite`、`folderId` 和 `requestId`，不创建文件夹 |
| 只新建策略文件夹，读写已授权 | 使用 `save_strategy_folder` 传 `name` 和 `requestId`，不移动任何系列 |
| 请求整理，仅只读或服务端尚无整理工具 | 解释权限或版本限制，不以新建版本或回测替代 |

参考 [Codex 插件](https://developers.openai.com/plugins/build/plugins)、[Claude Code 插件管理](https://code.claude.com/docs/en/plugins/install)和 [Claude Code 的 MCP 授权](https://code.claude.com/docs/en/mcp#authenticate-from-the-command-line)。
