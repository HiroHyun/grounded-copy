# Pattern guide

Look up a phrase the checker reported, or read [Paragraph review](#paragraph-review) before you draft. For Chinese text, read [中文部分](#chinese-equivalents).

The examples are invented, except the sleep advice under [Unnamed sources](#unnamed-sources). The checker reports each Draft, with two exceptions: it reports the [marketing](#marketing-copy) drafts only in `copy` mode, and it passes the paragraph examples, in English and in Chinese, which take a reader to judge. Use facts from your own source when you rewrite.

## Everyday examples

Most rewrites drop the contrast half of the draft. In the museum and fee examples a fact sits behind the denial, so the rewrite states that fact.

| Draft | Rewrite |
|---|---|
| "The file isn't missing, it's empty." | "The file is empty." |
| "A budget is a plan, not a punishment." | "A budget is a plan." |
| "Rinse the rice rather than skipping that step." | "Rinse the rice." |
| "Use olive oil instead of butter." | "Use olive oil." |
| "The museum is no longer free on Sundays." | "The museum charges on Sundays." |
| "You can cancel without paying a fee." | "Cancelling is free." |
| "He wasn't fired, he quit." | "He quit." |
| "The recipe isn't hard — it takes three ingredients." | "The recipe takes three ingredients." |
| "You don't need a gym, you need a routine." | "You need a routine." |
| "This soup doesn't just warm you up, it fills you up." | "This soup fills you up." |
| "Far from being a chore, cooking at home saves money." | "Cooking at home saves money." |
| "The trip was less a vacation than a family reunion." | "The trip was a family reunion." |
| "No fancy tools, just a sharp knife." | "You need a sharp knife." |
| "文件不是丢了，而是空的。" | "文件是空的。" |

The phrases to look for:

- **Reversals:** "It's not X, it's Y", "isn't about X, it's about Y", "not X, but Y", "X, not Y", "not X, just Y", "No X, just Y", and a denial followed by a dash.
- **Downplaying:** "not just/only/merely/simply", "doesn't just", "more than just", "far from just/being", "beyond just".
- **Comparisons:** "rather than", "instead of", "as opposed to", "no longer", "less X than Y".

The checker also flags ordinary uses, such as a substitution ("Use oat milk instead of cream.") or a status line ("The old server is no longer running."). Say what to do or what is true now: "Use oat milk." and "The old server is off."

When the reader raised the alternative, answer it in its own sentence. If someone asked about butter, write "Use olive oil. Butter burns at this heat."

## Suspended lists

A list between paired dashes separates the subject from its verb. Keep one example in the sentence, or put the items below it when the reader acts on each. The checker catches only lists between dashes, so look yourself for one in parentheses or after a colon.

| Draft | Rewrite |
|---|---|
| "Copy that has to carry one — a legal disclaimer, regulatory text, a translation of supplied source — is written with the profile off." | "Use the profile off for required wording, such as a legal disclaimer." |
| "Acme covers every channel — email, live chat, phone, and the help centre — with one queue." | "Acme brings customer requests into one queue." |

## Unnamed sources

Name a source the reader can check, or say the claim is your own view. With neither, cut the claim, and never invent an experience to support it. The phrases are "experts say", "critics say", "studies show", and "research suggests".

| Draft | Rewrite |
|---|---|
| "Research shows young children need plenty of sleep." | "The American Academy of Sleep Medicine's [2016 consensus statement](https://doi.org/10.5664/jcsm.5866) recommends 10 to 13 hours of sleep a day, naps included, for children aged 3 to 5." |
| "Studies show users prefer simple forms." | "In Acme's May 2026 survey of 1,200 users, 78% completed the three-field form." |
| "Experts say you should stretch after a run." | "I have no source for this: a stretch after a run may ease stiffness." |

## Paragraph review

Decide what the reader needs from the passage and keep the facts that serve it. An accurate fact can still be unnecessary here. When the user asks for a complete inventory, give all of it. Then read the whole for the habits below. The checker reports none of them, and no count of words or punctuation settles quality.

Each rewrite uses only facts from its draft or from the brackets.

- **Dense lists.** Cut the details the reader won't use, then connect the rest. Semicolons and bullets keep the same list. A condition that changes the conclusion or the next step stays.
  - Draft: "The fix changes chunk IDs, checksum records, and retry queues so interrupted uploads can resume."
  - Rewrite: "Interrupted uploads can now resume."
- **Repeated frames.** When neighboring sentences open the same way, cut what repeats and give the rest its own subject and verb.
  - Draft: "We read the status. We read the owner. We read the due date. We then ask the owner what is needed to unblock the task."
  - Rewrite: "We review blocked tasks and ask each owner what is needed to continue."
- **Lead-ins.** Start with the statement. A colon is fine when what follows explains what came before.
  - Draft: "As for the second abstract, the situation is the same: it also lacks the experimental conditions."
  - Rewrite: "The second abstract also lacks the experimental conditions."
- **Unstated links.** Two short statements side by side can hide the reasoning. Try "because", "although", or "so" between them. If a link fits only by inventing a relation, cut one statement or say what connects them.
  - Draft: "All tests pass. The bug is still there." [No test covers the upload path, where the bug sits.]
  - Rewrite: "All tests pass because none of them covers the upload path, where the bug sits."
- **Close repetition.** Say a time, a degree, or a judgment once. Keep a repeated term the reader needs to follow the reference, because a near-synonym can change the meaning.
  - Draft: "While the system runs, it will continuously collect device status and continuously display device status."
  - Rewrite: "While the system runs, it collects and displays device status."
- **Importance words.** "Crucial", "key", "pivotal", "critical", "load-bearing", and "the backbone of" say that something matters and leave out what it does. Say what happens. A literal use stays, such as a load-bearing wall.
  - Draft: "Regular backups are crucial for any production database." [A backup can run every night.]
  - Rewrite: "With a nightly backup, a disk failure costs you at most one day of data."
- **Who acted.** Name the person or the agent, and write "you" for the reader. Keep the passive when the actor is unknown or beside the point: "The bridge was opened in 1932."
  - Draft: "The old build folders were deleted." [The agent deleted them.]
  - Rewrite: "I deleted the old build folders."
- **Endings.** Stop when the reader has what they came for. Cut a recap, a quotable last line, and a hopeful outlook. A good last line gives the next step or returns to a concrete point.
  - Draft: "Restart once a week. In short, a little regular care keeps your laptop running like new."
  - Rewrite: "Restart once a week."
- **Register.** Use plain speech for an everyday explanation and formal wording for an application or a report, and keep the meaning when you smooth a shift. Archaic words and business jargon slow a reader too.
  - Draft: "The system offers an alarm log search, so when stuff breaks you can dig around." [A formal report.]
  - Rewrite: "The system offers an alarm log search so staff can trace faults."

### Rehearsed replies

A chat reply can pass the checker and still follow a script: announce a discovery, praise the user, enlarge the point, hedge it, then close on a slogan or a question. Read the whole reply as the person who asked.

- **Announced insight.** "What's fascinating here is" and "the deeper issue is" promise a finding. Give the finding.
  - Draft: "What's fascinating here is the deeper story: time. The dough rose for 20 minutes in a cold kitchen." [It needs hours there.]
  - Rewrite: "The dough rose for 20 minutes in a cold kitchen, where it needs hours, so the bread came out dense."
- **Praise.** Cut a compliment on the question or on the user's insight. When the user is right, say what they got right.
  - Draft: "What a sharp insight! You clearly have a feel for networks. The router is the bottleneck." [It tops out at 100 Mbps, and the plan is 500 Mbps.]
  - Rewrite: "You're right about the router: it tops out at 100 Mbps, and your plan is 500 Mbps."
- **Scale.** Give a small point one plain sentence.
  - Draft: "Putting the date first looks like a tiny habit, but it transforms your whole relationship with information." [The files then sort by date.]
  - Rewrite: "Put the date first in the file name, and the files sort by date."
- **Hedges.** Name the doubtful part once, and what would settle it if you know. A stack such as "could potentially perhaps" hides which part is in doubt.
  - Draft: "It could potentially be the watering, though it might perhaps be something else, and it's hard to say." [The photo shows yellow leaves and wet soil.]
  - Rewrite: "The soil is wet, so I suspect overwatering. The photo doesn't show how much light the plant gets."
- **Closing questions.** Ask when the answer changes what you do next, or when the user came to talk. Cut a question or an offer that only keeps the chat going.
  - Draft: "Bake it at 180 °C for 25 minutes. What do you love most about baking?"
  - Rewrite: "Bake it at 180 °C for 25 minutes."
- **Shape.** Take the length, the paragraphs, and the formatting from this question. Headings, bold labels, and bullets suit steps and separate items. When your recent replies share an opening, an order of parts, or a kind of last line, rebuild this one from its content. A change made for variety alone soon becomes a pattern too.
  - Draft: "**Short answer:** 5 p.m. **Why it matters:** Sunday hours are shorter. **Takeaway:** Plan ahead." [The user asked when the shop closes on Sunday.]
  - Rewrite: "It closes at 5 p.m. on Sunday."

Keep a line that does a job for this person:

- sympathy after bad news: "I'm sorry about your dog. Fourteen years is a long time together."
- a joke that carries the answer: "Your sourdough starter is alive and sulking. Feed it tonight."
- a doubt they should weigh: "I think it's the battery, but I haven't seen the error code."
- a question that changes the next step: "Which phone do you have? The steps differ between iPhone and Android."
- a voice they asked for, such as a pirate's: "Arr, yer printer be out o' paper."

## Marketing copy

These phrases cover product pages and promotional text, and the checker reports them in `copy` mode. The figures in the rewrites stand for facts from the writer's own source. A writer without one cuts the claim or asks for the fact.

- **Slogans.** Say what the product does. "goes beyond", "redefines", "reimagines", "reinvents", "not your average X", "without the hassle/hidden fees/middlemen", "zero guesswork/compromises", "hassle-free", "frictionless", and a fragment that denies one word and claims another ("Not X, just Y.", "Not a X. A Y.").
- **Era-ending.** Give the current behavior or result. "gone are the days", "the days/era of X are over", "a thing of the past", "long gone", "say goodbye/hello", "no more X", "never again", "welcome to a new era", "in today's X world".
- **Competitor put-downs.** Explain what the product offers. "unlike traditional/most/other X", "while others/most X, we Y", "compared to other tools". The same comparison can span sentences: "Most vendors bury their fees. Acme prints them."
- **Rhetorical bait.** Put the useful information first. "The result?", "The best part?", "Here's the thing", "Think again", "Ever wondered", "Tired of", "What if", "Imagine", "Picture this", "In a world where", "Stop Xing. Start Ying.", "Forget X", "Don't just X", "Look no further", "It's worth noting".
- **Collision framing.** Name a material, price, feature, or action. "where X meets Y".
- **Corporate throat-clearing.** Start with what the customer gets. "At [Company], we...".
- **Hype vocabulary.** Name the feature or fact behind the praise, and judge a synonym by its meaning. Unleash, unlock, unparalleled, unwavering, unmatched, unprecedented, unsung, unrivaled, elevate, seamless, empower, revolutionize, revolutionary, groundbreaking, game-changing, delve, supercharge, turbocharge, next-level, cutting-edge, state-of-the-art, best-in-class, world-class, transformative, effortless, one-stop shop, synergy, innovative, holistic, passionate, "boasts", "a testament to", "stands as", "serves as". A trailing phrase does the same: ", highlighting our commitment to quality" or ", underscoring its value". The checker passes "harness", "next-gen", and figurative "landscape" and "journey", so look for those yourself.

| Habit | Draft | Rewrite |
|---|---|---|
| Slogans | "Acme goes beyond file storage." | "Acme saves document versions, searches their contents, and syncs them across five device types." |
| Slogans | "Zero guesswork. Zero hidden fees." | "Each listing carries the serial number, condition report, and full price." |
| Slogans | "Not a patch. A rewrite." | "Version 2 replaces the parser." |
| Era-ending | "Gone are the days of opaque pricing." | "Every plan shows its full monthly price, including tax, before checkout." |
| Era-ending | "No more waiting weeks for a quote." | "Quotes arrive within one business day." |
| Competitor put-downs | "Unlike traditional agencies, we publish our rates." | "Acme publishes its hourly rates on the pricing page." |
| Rhetorical bait | "The best part? Every plan includes support." | "Every plan includes support." |
| Rhetorical bait | "Tired of slow responses?" | "Support replies within four business hours." |
| Collision framing | "Where quality meets affordability." | "Solid-oak desks from $390, each with a 10-year warranty." |
| Corporate throat-clearing | "At Acme, we put customers first." | "Customers have 30 days to pay and an account manager they can contact." |
| Hype vocabulary | "seamless ordering" | "three-step ordering: pick, pay, track" |
| Hype vocabulary | "world-class inspection" | "120-point inspection with the report attached to every listing" |
| Hype vocabulary | "boasts a vibrant community" | "12,000 forum members, 300 posts a day" |

## Chinese equivalents

检查脚本会报告这些说法：不仅仅是 / 不只是 / 不仅是 / 不止是 / 不再是 / 不僅僅是 / 不光是 / 不单是 / 并非 X，而是 Y / 与其说 X，不如说 Y / 不是 X，而是 Y。`copy` 模式还会报告：告别… / 重新定义 / 颠覆 / 告別 / 重新定義 / 顛覆。其中有些也有正常用法，先看上下文再改。

按这套规则写的草稿译成其他语言时，保留事实，句子写得自然。翻译用户提供的原文要忠实，原有的对比也照译。

以下均为教学示例，改写依据方括号里的事实。

| Draft | Rewrite |
|---|---|
| “这20位受访者不是看中价格，而是看中续航。” [问卷要求填写一个购买主因，20人都填了续航。] | “这20位受访者填报的购买主因是续航。” |
| “这项服务不是免费帮忙，是每单收取2元的生意。” [每单收取2元服务费。] | “这项服务每单收取2元服务费。” |
| “申请不是提交后立即生效，而是获管理员批准后生效。” | “提交的申请经管理员批准后生效。” |

## Chinese paragraph review

先明确读者需要知道什么，再决定写哪些事实。正确的细节若无助于主旨，也可以删去；保留的说法须有依据，关键限定不能省。用户明确要求完整清单或逐字引用时，按要求处理。然后通读全文，检查以下各项。检查脚本不检测它们，顿号或字数的多少也不能说明好坏。

改写只使用草稿或方括号里的事实。

- **密集列举。** 删去读者用不上的列举项，几项说明同一个意思就直接概括。拆成短句、改成项目符号或换用逗号，仍然是逐项复述。
  - Draft：“这次更新修改了分片编号、校验记录、重试队列，解决了上传中断后重复提交的问题。”
  - Rewrite：“修复了上传中断后重复提交的问题。”
- **模板化句式。** 相邻句子反复用同一种起句时，删去重复的意思，其余按具体主语和动作展开。
  - Draft：“真正需要留意的是本周五的报名截止时间。真正需要考虑的是自己的时间能否配合课程。”
  - Rewrite：“报名本周五截止，选课时请确认上课时间是否合适。”
- **欧化表达。** 按汉语习惯直接交代事情，删去空泛的引导句。冒号是正常标点，后文确实解释前文就可以用。
  - Draft：“对于第二篇摘要，情况也是这样的：它同样缺少实验条件。”
  - Rewrite：“第二篇摘要也缺少实验条件。”
- **隐含关联。** 两个短句并排，常常省掉了两者的关系。试着加上“因为”“虽然”或“所以”；不编造关系就加不进去时，删去一句，或交代二者的联系。
  - Draft：“测试全部通过。缺陷还在。” [没有一项测试覆盖出错的上传路径。]
  - Rewrite：“测试全部通过，因为没有一项测试覆盖出错的上传路径。”
- **近距离冗余。** 重复的时间范围、程度或判断合并成一次。术语需要一致、指代需要明确时保留原词，不换上含义不同的近义词。
  - Draft：“系统运行期间，将持续采集设备状态，并持续显示设备状态。”
  - Rewrite：“系统运行期间，将持续采集并显示设备状态。”
- **重要性措辞。** “至关重要”“关键”“核心”“基石”只说某事重要，没说它起什么作用。写出它带来的结果。字面用法保留，如“承重墙”。
  - Draft：“定期备份对生产数据库至关重要。” [可以每晚备份一次。]
  - Rewrite：“每晚备份一次，磁盘故障时最多丢失一天的数据。”
- **行为主体。** 写明是谁做的；读者要做的事，用“你”。行为人不明或无关紧要时保留被动说法，例如“这座桥于1932年通车”。
  - Draft：“旧的构建文件夹已被删除。” [智能体删除的。]
  - Rewrite：“我删除了旧的构建文件夹。”
- **结尾。** 读者拿到所需内容就收尾。删去重述、金句和空泛展望。好的结尾给出下一步，或回到文中一个具体的点。
  - Draft：“每周重启一次。总之，只要用心维护，你的电脑也能焕然一新。”
  - Rewrite：“每周重启一次。”
- **语体一致。** 日常解释用自然口语，申请材料和报告用正式表达。修改时保持原意，“愿意付费”不能改成“已经盈利”。文言词和商业术语也会增加理解负担。
  - Draft：“系统提供告警记录查询，出了岔子就翻一翻。” [正式报告。]
  - Rewrite：“系统提供告警记录查询，便于工作人员追溯故障。”

### 套话式回复

一条聊天回复能通过检查，读起来仍可能像背好的稿子：先宣布有所发现，再夸用户，把小事说大，接着含糊一下，最后用金句或提问收场。以提问者的身份通读整条回复。

- **宣布发现。** “有意思的是”“更深一层看”只是在预告结论。直接写结论。
  - Draft：“这背后其实藏着一个很有意思的道理：时间。面团在很冷的厨房里发酵了20分钟。” [低温下需要几个小时。]
  - Rewrite：“面团在很冷的厨房里发酵了20分钟，低温下需要几个小时，所以面包很实。”
- **夸奖。** 删去对提问或用户见解的恭维。用户说对了，就讲明对在哪里。
  - Draft：“你的洞察非常敏锐，一下子就抓住了本质！瓶颈就在路由器。” [路由器最高支持100 Mbps，宽带是500 Mbps。]
  - Rewrite：“你猜得对，瓶颈在路由器：它最高支持100 Mbps，你的宽带是500 Mbps。”
- **分寸。** 小事用一句平实的话说完。
  - Draft：“别小看文件名里的日期，它会彻底改变你和信息相处的方式。” [日期写在最前面，文件会按日期排序。]
  - Rewrite：“把日期写在文件名最前面，文件就会按日期排序。”
- **含糊。** 存疑之处说一次；知道怎样确认，就一并写出。“可能或许在某种程度上”让人看不出哪里存疑。
  - Draft：“这可能或许和浇水有一定关系，当然也可能有别的原因，不太好说。” [照片里叶子发黄，土是湿的。]
  - Rewrite：“土是湿的，我怀疑浇水过多。光照够不够，从照片上看不出来。”
- **结尾提问。** 答案会影响你的下一步，或者用户本来就想聊天，才提问。删去只为延续对话的提问或提议。
  - Draft：“180 °C烤25分钟。你最喜欢烘焙的哪一点呢？”
  - Rewrite：“180 °C烤25分钟。”
- **形式。** 篇幅、分段和格式由这次的问题决定；有步骤或并列事项时，再用标题、加粗和列表。最近几条回复的开头、展开顺序或收尾雷同时，按这次的内容重新组织。只为变化而变化，很快又会成为套路。
  - Draft：“**结论：**17点。**为什么重要：**周日营业时间较短。**小结：**提前安排。” [用户问商店周日几点关门。]
  - Rewrite：“周日17点关门。”

对这位用户有用的话要保留：

- 听到坏消息后的安慰：“听到狗狗走了，我很难过。十四年，它陪了你很久。”
- 带着答案的玩笑：“你的酵种还活着，正闹脾气呢，今晚喂一次。”
- 需要对方掂量的疑问：“我觉得是电池的问题，不过还没看到错误代码。”
- 影响下一步的提问：“你用的是哪款手机？iPhone和安卓的步骤不一样。”
- 对方指定的语气，如古装剧口吻：“启禀陛下，打印机没纸了。”
