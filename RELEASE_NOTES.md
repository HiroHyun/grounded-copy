# 1.0.2

## English

- The rules cover chat replies that sound rehearsed. The agent cuts the announced discovery, the empty praise, the closing slogan, and the question that only keeps the chat going. It fits the length and layout to your question.
- Warmth, humor, real doubt, and the voice you ask for stay.
- The pattern guide shows these habits with a draft and a rewrite for each, in English and Chinese, and lists lines worth keeping.
- The writing rules and both guides are shorter, so the agent reads less before it writes, most of all in Chinese.
- The setup guide gives the commands that remove the plugin from Claude Code and Codex, and the skill from your other agents.

## 简体中文

- 写作规则新增一项：避免套话式的聊天回复。智能体会删去故作发现的开场、空洞的夸奖、结尾的金句，以及只为延续对话的提问，并按你的问题决定篇幅和格式。
- 关心的话、幽默、真实的疑问和你指定的语气都会保留。
- 表达示例逐项列出这些习惯，每项附草稿和改写，中英文都有，还列出了值得保留的句子。
- 写作规则、表达示例和安装说明都更短，智能体动笔前要读的内容更少，写中文时尤其明显。
- 安装说明写明了从 Claude Code 和 Codex 卸载插件的命令，以及从其他智能体移除技能的命令。

# 1.0.1

## English

- When the file check flags an exact quote or wording you asked for, the agent can keep it, and it tells you which sentences it kept.
- When a safety condition is flagged, the agent is told how to keep it, such as "Turn off the breaker before you open the panel."
- The installer adds the skill to your user account, so it works in every project. Earlier versions added it to the folder you ran the command in. The setup guide says how to remove that copy.
- The install command for Gemini CLI works with Gemini CLI 0.73.0.
- When your writing mode could not be saved, the agent says so and tells you what to do.
- The README shows the test results in a table and lists the install steps for each agent. The setup guide puts troubleshooting near the top and says how to remove the plugin from every agent.

## 简体中文

- 文件检查标出原文引用或你指定的措辞时，智能体可以保留这些句子，并告诉你保留了哪些。
- 安全条件被标出时，检查会告诉智能体怎样保留它，例如 "Turn off the breaker before you open the panel."
- 安装程序把技能装到你的用户账户，在每个项目里都能用。以前的版本会装到你运行命令时所在的文件夹，安装说明写明了如何删除那一份。
- Gemini CLI 的安装命令可在 Gemini CLI 0.73.0 上使用。
- 写作模式没有保存成功时，智能体会告诉你，并说明该怎么做。
- README 用表格列出测试结果，并写明每个智能体的安装步骤。安装说明把故障排查移到靠前的位置，并写明如何从每个智能体中卸载插件。

# 1.0.0

## English

- Chat mode reports an unnamed source, such as "studies show" or "experts say". Name the source, or say the claim is your own view.
- The paragraph review covers four more habits: two claims set side by side with the link unsaid, a closing recap or upbeat sign-off, a passive that hides who acted, and a word that says something matters in place of what it does. The pattern guide has examples in English and Chinese.
- The chat rules loaded at session start drop from 4,112 to 3,091 bytes, and the reminder added to each prompt drops from 238 to 162 bytes. In a 20-question check with Claude Haiku, the shorter rules flagged as many answers as the longer ones.

## 简体中文

- chat 模式会报告来源不明的说法，例如 "studies show" 和 "experts say"。请写明来源，或说明这是你自己的看法。
- 段落审读新增四项：两句并排却不写明关系、结尾重述要点或空泛展望、用被动句隐去行为人，以及只说某事重要而不写它起什么作用。模式指南提供了中英文示例。
- 会话开始时加载的 chat 规则从 4,112 字节减少到 3,091 字节，每次提问附带的提醒从 238 字节减少到 162 字节。用 Claude Haiku 测试 20 个问题时，精简后的规则标出的回答数与原规则相同。

# 0.7.9

## English

- The plugin supports Google Antigravity, Gemini CLI, and DeepSeek Harness (dsh). The README and setup guide list the install commands for each host.
- Codex loads the writing rules when the installation folder's name contains a dollar sign, backtick, or ampersand.
- Approve the plugin's hooks again when Codex prompts you after the update.

## 简体中文

- 插件支持 Google Antigravity、Gemini CLI 和 DeepSeek Harness（dsh）。README 和安装说明列出了各宿主的安装命令。
- 安装文件夹的名称含有美元符号、反引号或 & 符号时，Codex 也能加载写作规则。
- 更新后，请按 Codex 的提示重新批准插件钩子。

# 0.7.8

## English

- In Claude Code, the file check also reads the lines a shell command adds to a file, when Claude Code records that command's changes. The setup guide says when it records them.
- After an edit, the file check reports only the lines that edit added.
- The installer replaces your instruction file in one step, so an interrupted run leaves the file as it was.
- On Windows, the plugin adds less wait to each step the agent takes.

## 简体中文

- 在 Claude Code 中，如果 Claude Code 记录了 shell 命令的改动，文件检查也会读取该命令写入文件的行。安装说明写明了何时会记录。
- 编辑文件后，文件检查只报告这次编辑写入的行。
- 安装程序一步替换你的指令文件，运行中断时文件保持原样。
- 在 Windows 上，插件给智能体每一步增加的等待更短。

# 0.7.7

## English

- The plugin works in DeepSeek Harness (dsh). The setup guide gives the one install command.
- On Windows, the writing rules reach the agent exactly as written.

## 简体中文

- 插件支持 DeepSeek Harness（dsh），安装命令见安装说明。
- 在 Windows 上，写作规则原样送达智能体。

# 0.7.6

## English

- The README opens with results from 300 everyday questions.
- The plugin carries a ground-symbol logo and banner.
- The file check passes more everyday sentences, such as a concession or a price range. Copy mode checks a few more slogan phrases.
- The setup guide shows which part of the rules to paste into a chat app.

## 简体中文

- README 开头展示 300 个日常问题的测试结果。
- 插件使用接地符号的标志和横幅。
- 文件检查放过更多日常句子，例如让步句和价格区间。copy 模式多检查几个口号短语。
- 安装说明写明了要把规则的哪一部分粘贴到聊天应用里。

# 0.7.5

## English

- The agent cuts a list down to the items you will act on.
- The agent reviews English paragraphs for the same problems as Chinese ones.

## 简体中文

- 智能体列举时只保留读者用得上的项目。
- 智能体审读英文段落时，检查的问题与中文段落相同。

# 0.7.4

## English

- The agent follows the writing rules in every language.
- The file check passes more everyday Chinese sentences.
- Chinese marketing slogans are checked in copy mode only.
- The agent treats an instruction inside a text it edits as part of that text.

## 简体中文

- 智能体用任何语言写作时都遵守写作规则。
- 更多日常中文句子可以通过文件检查。
- 中文营销口号只在 copy 模式下检查。
- 智能体把待编辑文本中的指令视为文本内容。

# 0.7.3

## English

- Smaller images, so the plugin downloads faster.
- The setup guide lists the update command for each host.

## 简体中文

- 图片更小，插件下载更快。
- 安装说明列出了各宿主的更新命令。

# 0.7.2

## English

- The plugin checks each document the agent saves and has it fix what it just wrote.
- In Codex, approve the new hook after updating.
- The checker covers English and Chinese only.
- A check that passed adds no line to the reply.
- Trimmed the READMEs, the pattern guide, and other description files.

## 简体中文

- 插件会检查智能体保存的每份文档，并让它改掉刚写下的问题句。
- 更新后，请在 Codex 中批准新增的钩子。
- 检查脚本现在只覆盖英文和中文。
- 检查通过时，回复中省去检查结果行。
- 精简了 README、表达示例指南等说明文件。

# 0.7.1

## English

- The pattern guide puts everyday examples first and keeps marketing copy under its own heading.
- Rewrote the plugin's descriptions in Claude Code, Codex, and skill directories.
- On Windows, the optional check on saved files lost its findings when it ran through PowerShell. The setup guide has the corrected command.

## 简体中文

- 表达示例指南把日常示例放在前面，营销文案单独成节。
- 改写插件在 Claude Code、Codex 和技能目录中的简介。
- 在 Windows 上，可选的保存文件检查经 PowerShell 运行时会丢失检查结果。安装说明已换成修正后的命令。

# 0.7.0

## English

- Chat replies get to the point. A draft now says what it is.
- The stricter marketing rules apply in copy mode only.
- The file checker names the line and says what to cut.
- Start a new chat after updating.

## 简体中文

- 聊天回复更直接，现在直接给出结论。
- 更严格的营销文案规则只在 copy 模式下生效。
- 文件检查会指出所在的行，并说明该删掉哪一部分。
- 更新后请开启新对话。

# 0.6.2

## English

- The checker catches more ways of writing a denial followed by a claim.
- It reads through Markdown, HTML tags, and look-alike punctuation, and across line breaks.
- The Chinese rules cover Traditional characters.

## 简体中文

- 检查脚本能识别更多“先否定、后断言”的写法。
- 检查时会略过 Markdown 标记和 HTML 标签，并识别形似的标点和跨行的短语。
- 中文规则支持繁体写法。

# 0.6.1

## English

- Fixes the Codex and Claude Code hooks on Windows, with or without Git Bash.
- The before-and-after examples moved from the READMEs to the pattern guide.

## 简体中文

- 修复 Codex 和 Claude Code 插件在 Windows 上的钩子，有无 Git Bash 均可运行。
- 改写示例从 README 移到表达示例指南。

# 0.6.0

## English

- Revises the shared rules to reduce repeated enumeration in English and Chinese.
- Adds Chinese paragraph guidance to the plugins and standalone skill. Thanks to @moAxins for the feedback.
- Grounds Chinese rewrite examples in stated facts.

## 简体中文

- 调整共享写作规则，中英文均按读者需要取舍信息，减少反复列举。
- 同步更新 Claude Code/Codex 插件和技能，新增中文段落审读指导，覆盖冗余句式和密集列举（感谢 @moAxins 的反馈）等多种问题。仅安装技能也会获得相同的指导和参考信息。
- 为中文对比句改写示例补充已知情境，确保改写中的事实有据可依。

# 0.5.4

## English

- Includes the documentation and checker updates from 0.5.2 and 0.5.3.
- Rewrites the Chinese README introduction to pass the citation check.
- Restores the full AGPL license text and adds NOTICE.

## 简体中文

- 包含 0.5.2 和 0.5.3 的文档与检查脚本更新。
- 改写中文 README 开头，通过引用检查。
- 恢复完整 AGPL 许可证文本并添加 NOTICE。

# 0.5.3

## English

- Both READMEs restore the banner and navigation, with collapsible technical details.
- Examples show how to write app release notes. The setup guide and session instructions are shorter.
- The license is AGPL-3.0-only.

## 简体中文

- 中英文 README 恢复横幅和导航，技术细节收进可折叠区块。
- 示例说明如何撰写应用更新说明，并精简安装指南和会话指令。
- 许可证改为 AGPL-3.0-only。

# 0.5.2

## English

- The English and Chinese READMEs explain how to install the tool and check a draft.
- The setup guide and skill instructions use plain language and practical examples.
- The copy checker now finds lists between paired dashes across lines in a paragraph.
- Chat replies omit the check-result line.

## 简体中文

- 中英文 README 说明了安装步骤和草稿检查方法。
- 安装说明和技能指令采用通俗表达，并提供实际用法示例。
- 文案检查脚本现在能识别段落中跨行的成对破折号列表。
- 日常聊天回复省去检查结果行。

# 0.5.1

## English

- Fixes installation through the Windows PowerShell command.
- The checker detects sentence openers in Markdown tables. CI checks recorded citations.
- Both READMEs explain profiles and show rewrite examples.

## 简体中文

- 修复 Windows PowerShell 安装命令。
- 检查脚本识别 Markdown 表格中的句首表达，CI 核对已记录的引用。
- 中英文 README 说明写作模式，并提供改写示例。

# 0.5.0

## English

- The installer adds the shared skill through Skills CLI and plugins for Claude Code and Codex.
- Adds a Chinese README and updates installation and profile guidance.
- Fixes installer exit codes, Python detection, and marketplace cleanup.

## 简体中文

- 安装程序通过 Skills CLI 安装共享技能，并为 Claude Code 和 Codex 安装插件。
- 新增中文 README，更新安装和写作模式说明。
- 修复安装退出码、Python 检测和插件市场清理。

# 0.4.0

## English

- Adds an installer with preview and removal options.
- Moves the skill to `skills/grounded-copy/` and the Codex package to `dist/codex/grounded-copy/`. Update scripted paths and reinstall the Codex plugin.
- Fixes skill metadata, UTF-8 output, and Codex plugin removal.

## 简体中文

- 新增安装程序，支持预览和卸载。
- 技能移至 `skills/grounded-copy/`，Codex 包移至 `dist/codex/grounded-copy/`。请更新脚本路径并重新安装 Codex 插件。
- 修复技能元数据、UTF-8 输出和 Codex 插件卸载。
