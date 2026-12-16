<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github.com/user-attachments/assets/53e20949-13a7-4092-8008-5f68c1390b2a">
    <img src="https://github.com/user-attachments/assets/3350709a-b668-4416-911f-4a35cac9c23b" alt="Grounded Copy。“文件不是丢了，而是空的。”删去“不是丢了，而”。帮助 AI 清楚直接地表达。" width="960">
  </picture>
</p>

<p align="center">
  <strong>给 AI 智能体用的输出规则，附带文案检查脚本。</strong>
</p>

<p align="center">
  <a href="https://github.com/HiroHyun/grounded-copy/actions/workflows/copy-lint.yml"><img src="https://github.com/HiroHyun/grounded-copy/actions/workflows/copy-lint.yml/badge.svg" alt="Self-test status"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-AGPL--3.0--only-2ea44f.svg" alt="AGPL-3.0-only License"></a>
  <a href="https://www.skills.sh/hirohyun/grounded-copy"><img src="https://www.skills.sh/b/hirohyun/grounded-copy" alt="Skills CLI installs"></a>
</p>

<p align="center">
  <a href="README.md">English</a> ·
  <a href="README.zh.md">简体中文</a>
</p>

<p align="center">
  <a href="https://hirohyun.github.io/groundedcopy/zh/">产品网站</a> ·
  <a href="https://github.com/HiroHyun/groundedcopy">网站源码</a>
</p>

<p align="center">
  <a href="#try-it">试着用一次</a> ·
  <a href="#install">安装</a> ·
  <a href="#choose-a-writing-mode">选择写作模式</a> ·
  <a href="#how-it-works">工作原理</a> ·
  <a href="#before-and-after">改写示例</a> ·
  <a href="#more-help">更多说明</a>
</p>

# grounded-copy

一句话里，拿事实去对比没人提过的说法的那半句，智能体会删掉。“文件不是丢了，而是空的。”会变成“文件是空的。”

`grounded-copy` 对聊天回复和智能体写的文档都适用。产品页面和营销文案另有一个更严格的模式。

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github.com/user-attachments/assets/b05fee0b-75df-4fa4-bad0-1ea2c710267c">
    <img src="https://github.com/user-attachments/assets/a60ea723-4143-4ec4-a8e3-1fcf6261d8ae" alt="柱状图：含有 Grounded Copy 针对的句式的回答，有插件时占 14%，没有插件时占 64%，人写的回答占 20%。" width="880">
  </picture>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github.com/user-attachments/assets/4025f222-e6cc-47ab-985a-b0eaa5a1ee68">
    <img src="https://github.com/user-attachments/assets/65869bfd-c709-40cd-b08b-d24d7a5a8411" alt="对照表：使用 Grounded Copy 写一个回答，比先写再用 humanizer 技能改写少用 36% 的 token、少用 40% 的时间。" width="880">
  </picture>
</p>

| 每个回答 | 没有插件 | Grounded Copy | 先写，再用 humanizer 改写 |
|---|---:|---:|---:|
| **全部 300 个问题** | | | |
| 含有针对句式的回答 | 64% | 14% | |
| 英文单词 | 273.8 | 276.3 | |
| token | 22,871 | 23,084 | |
| **其中 100 个问题** | | | |
| 含有针对句式的回答 | 68% | 18% | 45% |
| 含有长破折号的回答 | 71% | 37% | 1% |
| 英文单词 | 280.1 | 283.8 | 287.0 |
| token | 22,441 | 23,501 | 36,957 |
| 秒 | 47.3 | 42.9 | 71.7 |

测试于 2026 年 10 月进行，使用 grounded-copy 0.7.0 和 Codex 中的 gpt-6.1-sol，问题共 300 个，来自五个 Stack Exchange 站点，句式由插件自带的检查脚本统计。针对句式指插件规则要删的说法，例如 “rather than”；同一批问题中，人写的回答有 20% 含有这类句式。秒数为中位数。token 是 Codex 为整个请求记录的数量，远多于回答本身。完整记录可在[结果页面](https://hirohyun.github.io/groundedcopy/zh/#results)下载。

<a id="try-it"></a>
## 试着用一次

Claude Code、Codex、Antigravity、Gemini CLI 和 dsh 的插件会在每个会话中加载已保存模式的规则，无需你额外下指令。在你切换之前，模式是 `chat`。开启会话，直接提问即可。Codex 首次提示时，请批准插件的钩子。

只安装技能时，请在请求中点名，例如“用 grounded-copy 回答”。

在不支持插件的聊天应用里，把规则粘贴到它的自定义指令中即可，[安装说明](skills/grounded-copy/references/setup.md#chat-apps)写明了要复制哪些部分。

写产品页面或营销文案时，先切换到 `copy` 模式。

<a id="install"></a>
## 安装

Antigravity、Gemini CLI 和 dsh 请看[只为一个智能体安装](#install-for-one-agent)。

Claude Code 和 Codex 用一条命令即可：它会为找到的每一个安装插件，并通过 Skills CLI 为你的其他智能体安装技能。命令需要 Python 3，安装技能还需要带有 `npx` 的 Node.js。命令会立即开始，不会先询问。想先看到具体步骤，请[在克隆的仓库里预览](skills/grounded-copy/references/setup.md#install-from-a-clone)。

**macOS、Linux、WSL 或 Git Bash：**

```bash
curl -fsSL https://raw.githubusercontent.com/HiroHyun/grounded-copy/main/install.sh | sh
```

**Windows PowerShell：**

```powershell
irm https://raw.githubusercontent.com/HiroHyun/grounded-copy/main/install.ps1 | iex
```

<a id="install-for-one-agent"></a>
### 只为一个智能体安装

Claude Code、Codex、Antigravity 和 Gemini CLI 的钩子需要 Python 3。没有 Python 3 时，钩子不起作用，也不会报错。

表中写着“克隆仓库后”的，请先运行：

```bash
git clone https://github.com/HiroHyun/grounded-copy
cd grounded-copy
```

| 安装到哪里 | 命令 |
|---|---|
| Claude Code | `claude plugin marketplace add HiroHyun/grounded-copy`<br>`claude plugin install grounded-copy@hirohyun-plugins -s user` |
| Codex | `codex plugin marketplace add HiroHyun/grounded-copy`<br>`codex plugin add grounded-copy@hirohyun-plugins` |
| Antigravity | 克隆仓库后运行 `agy plugin install ./dist/antigravity/grounded-copy`（或将该目录复制到 `~/.gemini/config/plugins/grounded-copy`） |
| Gemini CLI | 克隆仓库后运行 `gemini extensions install ./dist/gemini/grounded-copy` |
| 终端里的 DeepSeek Harness (dsh) | `dsh plugin --profile <profile> add github:HiroHyun/grounded-copy` |
| Skills CLI 支持的智能体 | `npx skills add HiroHyun/grounded-copy --skill grounded-copy -g --yes` |

`<profile>` 填你启动 dsh 时使用的配置，例如 `web`，安装后重启 dsh。使用 dsh 桌面版时，请打开 Plugins 页面，选择 Add plugin，输入 npm 包名 [`dsh-grounded-copy`](https://www.npmjs.com/package/dsh-grounded-copy)。

> [!TIP]
> 插件会在每次对话中应用规则，并保存你的写作模式。单独安装的技能只在智能体判断相关时加载。
>
> [安装说明](skills/grounded-copy/references/setup.md)中有安装检查、更新命令、Windows 使用说明和卸载方法。

<a id="choose-a-writing-mode"></a>
## 选择写作模式

选择会保存下来，重启后仍然有效。命令和提示信息里把模式称为 profile。

| 模式 | 适用场景 |
|---|---|
| `chat`（默认） | 日常交流和普通文档处理。 |
| `copy` | 产品页面、营销文案等。 |
| `off` | 需要保留原文表达，或采用其他写作风格的任务。 |

**Claude Code：**

```text
/grounded-copy:grounded chat
/grounded-copy:grounded copy
/grounded-copy:grounded off
```

输入 `/grounded-copy:grounded` 查看当前模式。

**Codex：**

```text
$grounded-profile chat
$grounded-profile copy
$grounded-profile off
$grounded-profile status
```

**Gemini CLI 和 dsh：**

```text
/grounded chat
/grounded copy
/grounded off
```

输入 `/grounded` 查看当前模式。

**Antigravity：**

让智能体运行 `grounded-profile`，并指定 `chat`、`copy`、`off` 或 `status`。

> [!IMPORTANT]
> **需要忠实翻译原文时，先切换到 `off`。** 否则，智能体可能为了遵守写作规则，删掉原文中有意义的对比。

<a id="how-it-works"></a>
## 工作原理

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github.com/user-attachments/assets/8158ddb1-c8f4-4479-9e8f-29104f8f4111">
    <img src="https://github.com/user-attachments/assets/5211fe96-d3a7-4541-88ec-d08db3302152" alt="一条规则：陈述事实；遇到否定说法，智能体逐一判断是删掉、说出背后的事实还是保留，以三份草稿和智能体写出的句子为例：事实本身已经回答了，就删掉前半句，“文件不是丢了，而是空的。” 变成 “文件是空的。”（标签：删掉）；背后有一个事实，就说出那个事实，“这项服务不是免费帮忙，是每单收取2元的生意。” 变成 “这项服务每单收取2元服务费。”（标签：说出事实）；警告本身就是事实，就保留，“不要把漂白剂和氨水混在一起。” 原样不变（标签：保留）。" width="880">
  </picture>
</p>

- 会话开始时，插件就加载规则，智能体的初稿已经遵守这些规则。
- 智能体保存 `.md`、`.txt` 或本地化文件时，插件检查这次新写的内容，智能体改写自己写的、被标出的句子。dsh 没有这项检查。
- 你自己输入的句子保持原样。原文引用和你指定的措辞也会保留，智能体会告诉你保留了哪些。

<a id="before-and-after"></a>
## 改写示例

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github.com/user-attachments/assets/ba15160f-8e9e-40d6-8244-186d430d89d1">
    <img src="https://github.com/user-attachments/assets/98f30873-d0d0-4cbb-9a16-d0072ed4456f" alt="同一个问题的两个回答：没有插件时，智能体写 “These are broad ranges, not deadlines.”；使用 Grounded Copy 时，它写 “These are broad ranges.”" width="880">
  </picture>
</p>

问题是 [“When do children become aware of time?”](https://parenting.stackexchange.com/q/20350)，由 Parenting Stack Exchange 用户 2221 提出，CC BY-SA 3.0。300 个问题中，有 151 个只有不用插件的回答含有针对句式，反过来的情况有 2 个。

[表达示例](skills/grounded-copy/references/patterns.md)中有更多改写方法。

<a id="more-help"></a>
## 更多说明

- [安装说明](skills/grounded-copy/references/setup.md)：安装检查、检查文件和问题排查。
- [写作规则](skills/grounded-copy/SKILL.md)：智能体读取的指令。
- [表达示例](skills/grounded-copy/references/patterns.md)：需要检查的措辞和改写方法。
- [贡献指南](CONTRIBUTING.md)：如何提交修改。
- [许可证](LICENSE)：AGPL-3.0-only，版权声明见 [NOTICE](NOTICE)。
