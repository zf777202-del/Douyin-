---
name: tool-vetting-github
description: GitHub工具Skill真伪成本license安全核查。Use when 核查工具Skill仓库。
---

# 工具核查

核查顺序：先找真身（仓库/官网/作者原话与评论，不只看画面）→ 分开真/夸大/没说 → 算全成本（生成费/额度/订阅/硬件/时间）→ 查 license 与商用边界 → 查安全（索 key/联网/二进制/脚本）→ 给管不管用与适用/不适用。引流话术（评论区扣导演/234/6 领地址）直接给公开链接，不去扣。

## 知识点

1. Fast Anything（AI科技视野「模型输出加速 8 倍」）：插件真、8.21 倍写在官方 benchmark，但加速的不是大模型推理/token 输出，是自己程序运行速度。8.21× 来自刻意做小的 Python 有序去重演示（724.0ms→88.2ms，9 次中位、95% 区间 7.76–8.93×、A/A 噪声 13.4%、内存比 1.01×，单台 i5-10500 自测未独立复现）；同表真实库 Zod 1.71×/1.31×、Vue 1.13×。判定：部分真、数字有出处、标题误导。挑表里最高一项+去重天然适合算法优化，I/O 主导程序不会快 8 倍。
2. Fast Anything 真身：EL4CTEO/fast-anything，CLI+MCP+编程 Agent 插件，MIT 或 Apache-2.0 双许可，建仓约 24 天 7,616 stars。工作流 Profile 找热点→私有副本改（同语言/移植 Rust/两者比）→验证输出/内存/回放测试→交错计时判 inconclusive 不许应用→看 diff apply/undo 回滚。真正写优化的仍是内置规则/人/Agent；需 Node 24.14+ 与 Git，Agent 额度另算；workload 以你的权限运行只应在可信项目。语言支持分层：Python/JS/TS 最完整，其余可能只有 profiler，CUDA 只测 host 不等于优化 GPU kernel；12 个公开仓库仅 2 个有内置编辑。
3. Scenario for Blender（阿博粒）：东西真但最贵代价全藏。官方扩展 GPL-3.0、更新活跃、9 通道（Image/Video/3D/Materials/Audio/Render Image/Render Video/Blockout/Environment）+Studio；没说的是官方标 Experimental、必须付费账号才有 API 权限免费版用不了、每次生成扣 CU（10 秒 Render Video 1,462 CU 约最低付费档整月额度）。画面是官方发布片+仓库截图+自制卡片，作者没实测无失败案例，旁白与画面两处错位是套素材证据。本地 MCP 默认 127.0.0.1:9876 无需凭据、本机任何程序能连，任意 Python 执行是 opt-in 默认关。
4. Patch Cloud Blender（阿博粒「16 个云端 Blender」）：工具真，与 Scenario 无关方向相反——Scenario 把生成塞进本地 Blender，Patch 把 Blender 5.2 本体搬上云让 Agent 并行无头会话。识别线索：字幕平台名 patch、终端 `pch.blender`、会话 ID ses_ 前缀。官方上限每 org 同时最多 16 会话、其中最多 1 个 GPU，视频「64 个会话」与文档对不上；无官方多 Agent 编排器，是多 Agent 各驱一会话靠 fork/文件/检查点交接。
5. Patch 成本算法：「约 1 美分」只算算力没算 Agent 模型费。1 credit=$0.01，small $0.50/小时、medium 100、large 200、加 L40S +200、L40S 渲染 $2.50/小时；送 500 starter credits 一次，之后买包 Stripe 付、Agent/API key 不能买；空闲 5 分钟暂停不收费、文件留 30 天、渲染先估价受 --max-cost 保护。限制：无窗口靠 look 看图、会话网络只通 GitHub/PyPI/extensions/Patch、外部权重先下本地再传、org 50GiB。平台闭源 SaaS，29 个 skills 开源（本体 EL4CTEO blender-skills MIT）。
6. Fable 5.2（阿博粒）：部分真、搬运合集、「吞掉游戏引擎和 3D 建模」是标题党。模型 2026-11-09 真发布、1M 上下文、API $8/$40 每百万 token；布加迪演示真且方法公开（Claude Code+Fable 5.2+High+ultracode+子 Agent 分部件+critic 对照参考图、2.5 小时、蓝图+多角度照片）；达芬奇是代码网页 3D 非 PDF 一键变模型、蜘蛛网纯代码 7330 滴自报无法核、侏罗纪段未找到确切原帖。成本藏：开头对比帧自曝单场景 $4.54/12 分半、Fable 常比 Opus 贵一倍；评论区无人复现全是失业焦虑。Blender 仍是执行端，模型只是写代码的手；强项硬表面/场景/程序化，人物脸与表演不在射程。
7. 导演级 Skill 真身（狒狒/多米同一项目别重复下）：Emily2040/seedance-2.0，MIT、约 8.6K stars、28 个子技能精确命中、v6.7.0。不是 App 不是生成器，是给 Claude Code/Codex 的 Markdown 写作规范+速查+示例。核心法：先填分镜表（机位/入画/视线/动作/光线/末帧）→纸上渲染逐行念（机位在哪/朝哪/谁看得见什么，纸上问题免费）→渲染成提示词散文（表里没有不许写、表里有不许漏）→每镜 lock line 重述光线/人物/站位/机位侧防切镜漂移→antislop 删 cinematic/epic/8K 空话换可执行细节。
8. 导演 Skill 没说的四件事：「全免费」只指 Skill，生成走 Seedance 2.0 按量付费（README 原话 Your video provider handles generation and its costs）；需 Agent 客户端+模型 API key，下仓库不会自己出片；方法是 Seedance 专用（按镜头顺序不按秒、6 秒默认、首尾帧），换 Kling/Veo/Runway 部分不通用；「闭眼照抄睁眼成片/对标好莱坞」是广告语/比喻，示例多标尚未渲染，纸上好看不等于渲染成立。安装脚本只复制文件不联网不读密钥、不自动提交生成——这类原话要引用核实。
9. 同项目重复引流识别法：README 截图同源、版本号作者对上、示例片段同名、子 Skill 名同源、star 数在增长区间、广告语相同（闭眼照抄）、结尾扣数字领地址。两条视频同一仓库换账号再讲，无新增信息量时明说，不重复下载不重复装。
10. arjun988/blender-skills：真热门仓约 7.6K+ stars（截图 5.4k 是旧数据、搜索索引多源不一致要写量级）、README 95 项（截图 94 新增 meshy-3d）、MIT、活跃。技能本体纯 Markdown（610 文件 549 个 .md、.claude/skills 95 目录+.cursor 镜像），无技能脚本，执行靠 BlenderMCP+uv、localhost:9876 本地无鉴权任意 Python 勿暴露公网；只有 meshy-3d 索 MESHY_API_KEY 付费，其余 94 项不索 key。风格/游戏类型包占一半以上，整包全装稀释触发增加上下文；只挑 animation/rigging/cartoon/vector/rendering/qa-review 借要点。已装 doubao_blender_skills 就是它的中文说明，装原包等于换英文原文。
11. AI 短剧 Skill 网盘清单核查法：只收公开链接、夸克接口免登录验活、百度无法打开标未验证、未下载先分主清单/大合集/线索/引流付费/失效。主清单 5 条（苦练打斗三件套、LibTV 4.21GB、OiiOii 2.88GB、青云漫剧 4.11GB、ComfyUI 184GB）与大合集 5 条（491GB–4.54TB 慎转存）体积先报；线索 8 条只有提取码没完整链接就只记帖子；付费引流（扫码付款/支付宝 14.9/按次 ¥0.2）不混入主清单；GitHub 开源同类可直接拉比网盘稳。script-writing-studio 已核：纯 Markdown 无脚本不索 key、手动调用，只装这一个不整仓。
12. Midjourney V9（橙橙）：真更新、作者说法对得上。2026-12-09 发布成默认替代 V8.2；「2K→4K」是新 4K 放大器（SD×4/HD×2 到 4096px）非原生直出 4K（原生 HD 仍 2048px），放大细节是模型画出来的要查边缘/皮肤/手指/小字；抖音图 1648×2944 平台压缩证明不了 4K。P 值（--p 个性化）拉到 85 风格仍漂：V9 全新基座非微调，官方兼容≠效果一致，sref/moodboard 已有失效反馈。价格不变但单张涨：HD 图 2 分钟 GPU vs V8.2 的 1.3 分钟贵约 54%、4K 放大 2.5 分钟；无官方 benchmark、无第三方收录时「更好」只有官方+体验帖。编辑模型仍 V8.2、Thinking 成本未公布别默认开。
13. 通用真伪分级：真（仓库/数字/功能实查对上）/部分真（真身真但标题挑最高值、藏成本、搬运合集）/广告语打折（免费只免本体、照抄成片、对标好莱坞、吞掉行业）。每条给判定词，不只复述视频。
14. 画面证据法：演示素材是官方发布片/X 帖截图/仓库截图还是作者实测？有无失败案例、提示词、连接过程、计费画面？旁白与画面错位、屏显数字（Generate 1,462 CU、对比帧 $4.54）往往自曝成本。评论区查复现反馈：无人照做成功、全是焦虑/求地址，与有人实测报错价值完全不同。
15. 成本全算：本体价+生成额度 CU/credits+订阅档+Agent 模型费+API key+硬件平台（Windows only/Mac 不行/GPU）+时间（20 小时/条、2.5 小时建模、渲染小时数）+抽卡倍数。免费 Skill、免费插件、开源仓都不等于免费出片。
16. License 分层：Skill MIT 不覆盖引擎（Remotion 3 人以上商用付费、团队 17 人）；无 LICENSE 只借方法论不搬代码；GPL 插件层自用出片无碍、分发改版需开源；source-available 禁逆向/禁 AI 分析不是开源；CC0 资产与 CC BY 署名分开记。
17. 安全只读核查：不运行脚本先 plain read；查二进制/混淆、索 key（哪个子项索、其余是否不索）、联网点与下载体积、subprocess/exec 用途、本地 MCP 无鉴权暴露面、安装脚本是否只复制文件。自动下载工具链（200MB–1.5GB）整合时不照搬 setup。
18. 维护与时效：建仓日期、最后推送（updated_at 是 star/issue 活动不等于代码更新）、release 数、star 多源不一致写量级、截图数字可能是旧版。很新（星数个位数/alpha/单人维护）要自验稳定性，不押生产。
19. 适用性落点：对当前项目有用哪一条（如 Blockout 灰盒锁场、分镜表七列、animation 走路四姿势）、不能直接用要改什么（横屏 15 秒参数改竖屏漫剧、人物锁定行换定妆要素）、不适用人群明说。值得借方法论≠值得整包安装。
20. 诚实说明固定三段：视频原话 / 我核实的（GitHub API/官网/文档实查日期）/ 推断与无法确认（具体平台花费、抽卡次数、原帖出处）。未安装未运行就明说，能力描述来自 README 不写成实测结论。

## 来源

- ~/workspace/downloads/aikeji-model-speedup-analysis.md
- ~/workspace/downloads/aboli-blender-agent-analysis.md
- ~/workspace/downloads/aboli-cloud-blender-agents-analysis.md
- ~/workspace/downloads/aboli-fable52-analysis.md
- ~/workspace/downloads/feifei-github-director-skill-analysis.md
- ~/workspace/downloads/duomi-github-director-analysis.md
- ~/workspace/downloads/arjun988-blender-skills-review.md
- ~/workspace/downloads/ai-shortdrama-skill-pan-links.md
- ~/workspace/downloads/chengcheng-v9-analysis.md
