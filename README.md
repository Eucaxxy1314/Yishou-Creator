# Yishou-Creator

中文原神短视频口播与易手游合作文案资料库。面向真人录制和跨 AI 工具复用。没有商单要求时只写普通原神内容；用户提供初稿时先保留观点，再局部修正逻辑、事实和口播。

## 快速调用

Codex 和支持 Agent Skills 的工具可在项目目录读取：

`.agents/skills/yishou-genshin-copywriting/SKILL.md`

可显式请求 `$yishou-genshin-copywriting`。自动发现取决于宿主工具是否扫描项目级 `.agents/skills`，不能假设每个产品都已启用。若没有发现机制，在提示里明确要求使用此技能，并附上该目录的 Markdown 内容。无需绑定某个模型或插件。参考文件按任务读取，不必一次全部塞入提示。

示例请求：

> 请用本项目的 yishou-genshin-copywriting 技能修改下面这段原稿。保留我原来的核心判断，核对所涉及的游戏版本事实，先判断它属于普通内容、半植入还是全植入。没有合理广告切入时请指出。先读相关参考文件，优先局部修改。
>
> 【粘贴原稿、版本、广告任务和必要来源】

涉及实时机制或商单时，随请求注明地区、日期、目标版本、合作通知、投放平台以及你允许使用的服务说明。技能里的示例只用于迁移写作方法，不作为当前事实。

## 资料地图

- `.agents/skills/yishou-genshin-copywriting/SKILL.md` 是入口，规定按任务选读及创作、核查、修改、审核步骤。
- `references/advertising-rules.md` 划分全植入、半植入与普通内容，列出历史报价档案和当前待核合同信息。
- `references/writing-style.md` 记录明确风格要求、归纳偏好及局部改稿方法。
- `references/script-structure.md` 按配队、抽取、伤害对比等组织脚本，并标明一条历史半植入讨论。
- `references/yishou-selling-points.md` 把历史提及的卖点映射到玩家需求与发布前证据。
- `references/quality-checklist.md` 覆盖机制事实、数据、流量判断和交付前审核。
- `examples/approved-scripts.md` 保存迁移包中八项可追溯案例。案例包括原稿、历史可见片段、助手整理稿和创意方向，未声称均为最终发布稿。
- `examples/rejected-examples.md` 保存反面经验和修改方向。质疑或风险不等于已验证的播放失败。
- `knowledge/account-profile.md` 保存作者与账号画像的历史快照。
- `knowledge/migration-summary.md` 区分直接要求、归纳偏好、缺失项和案例完整度。

## 模拟能力测试

以下全部是**为建档而新写的模拟输入与演示**。不是迁移 ZIP 中的历史文案、用户经历、账号库存、发布成品或审核通过稿。正式投放前重核游戏版本、合作条件和平台规范。

### 测试 A｜配队主题的全植入

**模拟题目**　回坑玩家想找一个可以玩宵宫与行秋的号，应该看哪些条件。

**模拟口播**

回坑想找个能玩宵宫和行秋的号，  
不能只看角色有没有齐。

宵宫开战技后打普攻，  
想让行秋的剑雨跟上，  
行秋元素爆发得开得出来。

所以在易手游看到候选号，  
先看行秋的武器、充能和同队角色。  
能核实配置，再按自己想玩的循环确认条件；  
关键资料看不清，就先别只凭角色列表做判断。

阵容对上了，  
还得看循环能不能接起来。  
这才知道它是不是你想找的那种号。

**结果**　用玩家回坑找现成阵容的决策问题贯穿内容。删掉商业方案和候选号核对方法后，只剩角色机制，无法回答“怎么挑账号”。判为模拟全植入。没有宣称存在特定库存或成交，也没有捏造买号体验。该模拟只证明结构测试通过，不代表所有观众都适合换号。

### 测试 B｜生硬广告的自然修改

**模拟输入**　“最近想入坑退坑就来易手游，账号种类多价格便宜，售后无忧，赶紧来看看吧。”（模拟生硬广告词，不是用户原话。）

**模拟改稿**

如果你是回坑，想少花时间从头补阵容，  
可以先去易手游看看有没有合适的成品号或退游号。

有候选的话，先核角色和培养，  
报价与售后范围也要按当期说明确认。

**结果**　去掉强催促和“便宜”“无忧”等未经当期证据支持的承诺，品牌段由玩家需求引出。作为前后仍有独立游戏内容的视频中插时判为半植入；需要配合清楚的前后正文，不能孤立套用。

### 测试 C｜独立指出机制错误

**模拟错误句**　“行秋只开元素战技，切宵宫开战技打普通攻击，也会一直触发行秋的协同剑雨。”（模拟错句，不是用户稿或历史案例。）

**纠错**　这个因果不成立。行秋元素战技会造成水伤并生成雨帘剑，协同剑雨来自元素爆发的虹剑势，触发条件是当前场上角色进行普通攻击。应删掉“只开元素战技”这个前提。宵宫战技将普通攻击箭矢转为火元素伤害并提高普通攻击伤害，因此稿件仍需准确交代行秋爆发的启动条件与持续时间，不能笼统说“一直触发”。

**核对范围**　2026-12-31 对照可读取的 [行秋天赋资料](https://raw.githubusercontent.com/theBowja/genshin-db/main/src/data/ChineseSimplified/talents/xingqiu.json) 与 [宵宫天赋资料](https://raw.githubusercontent.com/theBowja/genshin-db/main/src/data/ChineseSimplified/talents/yoimiya.json)。资料未标注游戏版本。不能据此推断其他版本数值或枫丹之后的所有机制。

## Git 与安全

此目录由 Markdown、普通说明和示例组成，适合版本管理与审阅历史差异。迁移来源压缩包未复制到仓库。当前目录不含 API 凭据、密码、合同、账号后台截图或访问令牌；`.gitignore` 额外忽略常见私密文件和档案包。忽略规则是预防措施，不会自动清除已跟踪文件；每次提交前仍须检查暂存清单和 diff。本地暂未初始化 Git 仓库、创建 GitHub 仓库、提交或上传任何文件。

### 创建 GitHub 私有仓库并首次推送（PowerShell）

1. 登录 GitHub，点右上角 **+ → New repository**。仓库名可用 `Yishou-Creator`。选 **Private**，不要选择 Public。为避免与本地现有 README 或 .gitignore 冲突，初始化选项都留空，再创建仓库。
2. 在本机初始化并审阅将提交的本地文件：

   ```powershell
   Set-Location -LiteralPath "$env:USERPROFILE\Documents\ChatGPT\文案\Yishou-Creator"
   git init -b main
   git status --short
   git add -- README.md .gitignore .agents/skills/yishou-genshin-copywriting knowledge
   git diff --cached --check
   git diff --cached --stat
   git diff --cached
   ```

   确认暂存内容不含真实口令、令牌、商务合同、可识别的账号资料或不打算分享的内容。若有不应入库的文件，用 `git restore --staged -- 路径` 将其从暂存区移除，再复核。
3. 从刚创建的仓库页面复制 HTTPS clone URL，再关联并推送：

   ```powershell
   git remote add origin https://github.com/<你的用户名>/<私有仓库名>.git
   git branch -M main
   git push -u origin main
   ```

   按 Git Credential Manager 提示在浏览器完成 GitHub 登录。不要把个人访问令牌写进命令、远程 URL 或项目文件。
4. 刷新 GitHub 仓库页面，确认仓库可见性是 **Private**、文件清单正确，且没有误入私密资料。之后先看 `git status`，再按需 `git add`、审阅 `git diff --cached`、`git commit` 和 `git push`。始终保持仓库私有，除非你日后明确另作决定。

若 GitHub 组织设有 SSO、强制签名或分支策略，按仓库的认证与保护提示办理。不要为方便而把私密资料加入本仓库。
