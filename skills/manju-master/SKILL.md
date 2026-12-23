---
name: manju-master
description: 漫剧全流程总控：AI漫剧/短剧从选题扒剧、大纲剧本、人物定妆、场景资产、分镜站位、生图生视频、配音声音、剪辑质检到发布运营的总调度。Use when 做漫剧、AI短剧全流程、开新剧、续做某阶段、不知道该调哪个Skill时。单环节也可单独调用对应详细Skill。
---

# 漫剧全流程总控（manju-master）

用户2026-12-22定：可以走全流程，也可以单独调用详细Skill；调用时必须说明是哪个Skill、主要功能是什么。以后增量Skill同步更新本路由表。

## 调用规则
1. 全流程：用户说「做漫剧/按全流程走/开新剧」→ 调本Skill，从当前阶段起按路由表逐段走，每段先报「本段调用 X Skill，功能是…」，产出过门再进下一段。
2. 单环节：用户说具体事（出人物图/排分镜/写视频提示词）→ 直接调对应详细Skill，同样先报Skill名+功能，不必走全流程。
3. 漫剧话题先问要不要调用Skill（用户既定规矩）；例外 short-drama-teardown 直接调用不问。
4. 续做：先读项目状态账（进度/资产位置/待拍板项），不重问已定事项，不跳过未拍板项默认开工。

## 铁律
- 方向先拍板再写剧本；资产先定死再分镜；分镜先站位再镜头；生成前过连续性七查（storyboard-blocking）；抽卡前先算成本账（ai-short-drama-production 第11条量级，以控制台为准）。
- 只取增量：外部Skill/教学只合并合理增量，重叠对比哪个好保留哪个，不整套照搬。
- 用过的Skill标✅，未实测标⏳；实测翻车把教训写回对应Skill。

## 阶段路由表
| 段 | 阶段 | 调用Skill（功能） | 输入→产出 | 过门条件 |
|---|---|---|---|---|
| 0 | 选题扒剧 | short-drama-teardown（拆对标逐字稿/骨架/爽点，直接调用）；viral-account-formula（账号公式）；reference-intake-analysis（参考拆解） | 链接/视频→骨架分析卡 | 爽点骨架说清 |
| 1 | 大纲人物 | novel-outline（大纲）；novel-characters（人物）；short-drama-scriptwriter（PCE爽点）；ai-short-drama-production（管线知识/金手指修法/开拍前拍板清单） | 选题→大纲+人物表 | 方向/金手指/开场拍板 |
| 2 | 分集剧本 | novel-script（分集剧本+质量门）；short-drama-write（单集可拍摄+对白优化）；human-writing（台词去AI味）；short-drama-factory（工业化编剧+机检门禁，量产用） | 大纲→分集剧本 | 质量门全过 |
| 3 | 人物定妆 | character-design-refs（四视图/三视图/超模参数/活人感）；modern-supporting-characters（豪门配角6型）；character-designer-fan（设定图套装）；character-analyzer（人物道具场景视觉分析）；acting-emotion-control（36表情库/演戏防翻车）；inner-monologue-chibi（Q版内心独白） | 人物表→定妆图+表情库 | 用户确认定妆 |
| 4 | 场景资产 | scene-consistency（剖面/沙盘/正交俯视母版/切角度）；novel-art（美术）；lighting-cinematography（布光）；style-prompt-framework（风格）；ad-asset-bible（资产台账）⏳ | 剧本场景→场景图+台账 | 布局锁定不漂移 |
| 5 | 分镜站位 | storyboard-director-xiaomo（小墨6.1分镜）；novel-storyboard（故事版）；novel-staging（调度）；storyboard-blocking（衔接/空间调度/站位交接）；camera-language-aigc（运镜角度）；shot-director / cinematic-director / director-skill-prompts（导演提示词）；combat-director（打斗）；white-model-previz（白模走位） | 剧本→分镜表+站位图 | 连续性七查过 |
| 6 | 生图生视频 | visual-image（生图提示词）；visual-video（生视频导演编剧剪辑）；seedance2-prompt（Seedance2.0提示词）⏳；video-realism-director（真人感）；midjourney_prompt（MJ）；depth-video-control（深度控制）；hair-cloth-simulation（毛发布料） | 分镜→图/视频片段 | 抽卡成本在预算内 |
| 7 | 配音声音 | voice-prompt-designer（音色含方言）；voice-dubbing-ai（导演指令配音）；声音一致性Voicesheet方法（2026-12-18用户暂缓、未装：绕口令含全部发音+情绪标签生成声音→双面板参考视频左全身转身右脸特写对口型→存元素每条引用锁声音表情，中文需自适应声调）；sound-design（配乐/音效/环境声/静默四层）⏳；配音工具选型未拍板（MiniMax/Fish/Noiz） | 台词→配音 | 音色锁定 |
| 8 | 剪辑质检 | short-drama-edit（剪辑单/字幕/响度/混音）⏳；short-drama-review（跨镜连戏质检）⏳ | 片段+配音→成片 | 质检无硬伤 |
| 9 | 发布运营 | cover-title（封面标题成对设计）⏳；publish-ops（预审/评论区/复盘）⏳ | 成片→发布 | — |

## 增量同步规则
新Skill安装或旧Skill合并增量后：①在本表对应阶段加/改一行（Skill名+一句话功能+⏳/✅）；②同步副本到 ~/workspace/your_files/douyin-knowledge-skills/skills/manju-master/SKILL.md；③推GitHub仓库 Douyin-（用户确认后）；④报告用户改了哪段。

## 项目状态账格式
每项目一份：项目名/形态（集数×时长）/当前阶段/已定事项/待拍板项/资产位置（定妆图/场景图/台账路径）/成本账（已抽卡花费）。
